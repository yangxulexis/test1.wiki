import React, {Component} from 'react';

class Account extends Component {

    constructor(props){
        super(props);
        this.state = {
            showUsername: true,
            showEmail: true,
            showPassword: true,
            showName: true,
            showMobile: true,
            username:'',
            email:'',
            mobile:'',
            password:'',
            usernameValid: false,
            emailValid: false,
            mobileValid: false,
            passwordValid: false,
            nameValid: false,
            formErrors: { username:'', email:'', mobile:'', password:'', name:''}

        }
        
    }

    handleInput = (e) => {
        const name =  e.target.name;
        const value = e.target.value;
        this.setState({ [name]: value}, () => {this.validateField(name,value)});
    }

    validateField(fieldName, value){

        let fieldValidationErrors = this.state.formErrors;

        let emailValid = this.state.emailValid;
        let usernameValid = this.state.usernameValid;
        let mobileValid = this.state.mobileValid;
        let passwordValid = this.state.passwordValid;
        let nameValid = this.state.nameValid;

        switch(fieldName){
            case 'email':
                emailValid = value.match(/^(([^<>()\[\]\\.,;:\s@"]+(\.[^<>()\[\]\\.,;:\s@"]+)*)|(".+"))@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\])|(([a-zA-Z\-0-9]+\.)+[a-zA-Z]{2,}))$/);
                // emailValid = value.match(/^([\w.%+-]+)@([\w-]+\.)+([\w]{2,})$/i);
                fieldValidationErrors.email = emailValid? '' : 'Please enter a valid email';
            case 'username':
                usernameValid = value.match(/^[a-zA-Z\-]+$/) && value.length > 4;
                fieldValidationErrors.username = usernameValid? '': 'Plase enter a valid user name begin with letter and more than 4 digits';
            case 'mobile':
                mobileValid = value.match(/^[\+]?[(]?[0-9]{3}[)]?[-\s\.]?[0-9]{3}[-\s\.]?[0-9]{4,6}$/im);
                fieldValidationErrors.mobile = mobileValid? '' : 'Please enter a vilid phone number';
            

        }




    }



    onChange = (type) => {
        switch(type){
            case 'username':
                this.setState({ showUsername: !this.state.showUsername});
                break;
            case 'email':
                this.setState({ showEmail: !this.state.showEmail});
                break;
            case 'password':
                this.setState({ showPassword: !this.state.showPassword}) ;
                break;
            case 'name':
                this.setState({ showName: !this.state.showName}) ;
                break;
            case 'mobile':
                this.setState({ showMobile: !this.state.showMobile}) ;
                break;
        }
        
    }

    simpleInput(type, title){
        let value = this.state.username
        if (type === 'email'){
            value = this.state.email
        } else if(type === 'mobile'){
            value = this.state.mobile
        }
        return (            
                <div className="card border-dark mb-3">
                    <div className="card-header"><h4>Edit {title}</h4></div> 
                        <div className="card-body text-dark">
                            <h6 className="card-title">New {title}</h6>
                            <input type={type} name={type} required className="card-text form-control pull-left w-50" value={value}/>
                            <button type="button" className="btn btn-primary">Submit</button>
                            <button type="button" className="btn btn-primary" onClick={ () => this.onChange(type)}>Cancel</button>
                        </div>
                </div>
        )
    }

    nameInput = (type) => {
        return (
            <div className="card border-dark mb-3">
                <div className="card-header"><h4>Edit Name</h4></div> 
                    <div className="card-body text-dark">
                        <h6 className="card-title">New First Name</h6>
                        <input className="card-text form-control pull-left w-50"/>
                    </div>
                    <div className="card-body text-dark">
                        <h6 className="card-title">New Last Name</h6>
                        <input className="card-text form-control pull-left w-50"/>
                        
                    </div>
                    <div className="card-body text-dark">
                        <button type="button" className="btn btn-primary">Submit</button>
                        <button type="button" className="btn btn-primary" onClick={ () => this.onChange(type)}>Cancel</button>
                    </div>
            </div>
        )
    }

    passwordInput = (type) => {
        return (
            <div className="card border-dark mb-3">
            <div className="card-header"><h4>Edit Password</h4></div> 
                <div className="card-body text-dark">
                    <h6 className="card-title">New Password</h6>
                    <input className="card-text form-control pull-left w-50"/>
                </div>
                <div className="card-body text-dark">
                    <h6 className="card-title">Confirm Password</h6>
                    <input className="card-text form-control pull-left w-50"/>
                    
                </div>
                <div className="card-body text-dark">
                    <button type="button" className="btn btn-primary">Submit</button>
                    <button type="button" className="btn btn-primary" onClick={ () => this.onChange(type)}>Cancel</button>
                </div>
            </div>
        )
    }
        

    renderHelper(type, value, stateShow){
        let title = 'username';
        switch(type){
            case 'username':
                title = 'User Name';
                break;
            case 'email':
                title = 'Email';
                break;
            case 'password':
                title = 'Password';
                break;
            case 'name':
                title = 'Name';
                break;
            case 'mobile':
                title = 'Mobile';
                break;
        }

        if (stateShow){
            return (
                <div className="card border-dark  mb-3">
                    <div className="card-header"><h4>{title}</h4></div>
                    <div className="card-body text-dark ">
                        <h4 className="card-title">{value} <a  onClick={ () => this.onChange(type) } className="card-text pull-right">Change</a></h4>
                                                 
                    </div>
                </div>
            )
        } else {
            switch(type){
                case 'username': 
                    return this.simpleInput(type,'User Name');
                    break;
                case 'email':
                    return this.simpleInput(type, 'Email');
                    break;
                case 'password':
                    return this.passwordInput(type);
                    break;
                case 'name':
                    return this.nameInput(type);
                    break;
                case 'mobile':
                    return this.simpleInput(type, 'Mobile');
                    break;
                
            }
            
        }
        
        
    }
    
    render() {
        return (
            <div className="container-fluid container" >
                {this.renderHelper('username','shundao123',this.state.showUsername)}  
                {this.renderHelper('email','test@test.com',this.state.showEmail)}
                {this.renderHelper('password','*********',this.state.showPassword)}
                {this.renderHelper('name','John Doe',this.state.showName)}
                {this.renderHelper('mobile','4005006000',this.state.showMobile)}           
            </div>
        );
    }
}

export default Account;
https://github.com/learnetto/react-form-validation-demo/blob/master/src/Form.js
https://learnetto.com/blog/how-to-do-simple-form-validation-in-reactjs