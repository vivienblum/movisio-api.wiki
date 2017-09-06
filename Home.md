# API
* run `rails new movisio_api --api -T`
* run `bundle install`
* run `rails server -p 3001`
## User
* run `git checkout -b users`
* run `rails generate controller User`
* run `bin/rails generate model User username:string mail:string password:string image:string`
* run `bin/rails db:migrate`
* set `routes.rb`
* set action in `user_controller.rb`
  * index
  * create
  * show
* set auth
## Movie
* run `git checkout -b movies`
* run `rails generate controller Movie`
* run `bin/rails generate model Movie title:string runtime:integer rate:float image:string plot:text poster:string`
* run `bin/rails db:migrate`
* set `routes.rb`
* set action in `movie_controller.rb`
  * index
  * create
  * show