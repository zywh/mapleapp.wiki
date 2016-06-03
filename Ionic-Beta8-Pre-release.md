
Follow the instruction and made all changes 



###From DOS CMD
Clone:    	 >git clone https://github.com/zywh/mapleapp.git mapleapp8


### Go to DIR:   			
>cd mapleapp8
List branch :  		> git branch -a  



###Switch to dev branch :	
>git checkout -b dev8 origin/dev8

C:\ionic\mapleapp-beta7>git branch -a

`* dev8`
  `master`
  `remotes/origin/HEAD -> origin/master`
  `remotes/origin/dev`
  `remotes/origin/dev8`
  `remotes/origin/master`

### List branch again :  		
> git branch -a  
###Setup user/pass: 		
>git push     (Prompt username/password so MS code git can remember user/pass)
###Install NPM: 
>npm install  (Install all dependency based on packages.json)

### Install ionic-angular nightly build

>npm outdated

get latest nightly build and download

> npm install ionic-angular@2.0.0-beta.7-201606021731


