# designed-a-pricing-plANS-LAYOUT

.pricing-container{
  display:flex;
  flex-wrap:wrap;
  margin:50px;
  text-align: center;
  
  
}
h1{
  text-align: center;
}

.pricing-card{
  flexbox:space-between;
  flex : 0 0 200px;
  border : 2px solid black;
  display:flex;
   flex-direction: column; 
  gap: 20px;
  text-align: center;
  justify-content: space-between;
  
  
gap:50px;
width: 90px;
  height: 260px;
  border-radius:10px;
  padding:20px;
  margin-bottom:20px;
  
}

.basic-plan{
  order:0;
  background-color: lightblue;
  
}

.pro-plan{
  order:1;
  flex-grow :2;
  background-color: rgb(137, 150, 155);
}

.premium-plan{
  order:2;
  background-color: rgb(42, 171, 214);
}

button{
  transform: scale(1);
  width:100px;
  height:30px;
  margin-left:50px;
}

button:hover{
  background-color:yellow;
  transform: scale(1.2);
}


<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Pricing Plans Layout Page</title>
  </head>
  <link rel="stylesheet" href="styles.css">

  <body>
    <h1>Pricing Plans</h1>
    <div class="pricing-container">
      <div class="pricing-card basic-plan">
        <h2>Basic</h2>
        <p>$9/month</p>
        <button type="submit">Choose plan</button>
        </div>
       <div class="pricing-card pro-plan">
         <h2>Pro</h2>
         <p>$19/month</p>
         <button type="submit">Choose plan</button>
       </div>
        <div class="pricing-card premium-plan">
          <h2>Premium</h2>
          <p>$29/month</p>
          <button type="submit">Choose plan</button>
        </div>
    </div>

  </body>
</html>
