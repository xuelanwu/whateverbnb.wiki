```  
store = {
    session: {
         user: {
             firstName, 
             lastName,
             email,
             username, 
             id
          }
    },
    reviews:{
         review:{
               id,
               ReviewImages: [], 
               User:{
                   id, 
                   firstName, 
                   lastName
                },             
                createdAt, 
                updatedAt, 
                userId, 
                potId, 
                stars, 
                review
          }
    },
    spots: {
       spot: {
          id,
          ownerId,
          Owner: {
            id, 
            firstName, 
            lastName
            },
           SpotImage: [],
           address,
           city, 
           state, 
           country,
           name, 
           description, 
           avgStarRating,
           numReviews,
           price, 
           updatedAt, 
           createdAt,
           lat, 
           lng
          }
    },
}
```