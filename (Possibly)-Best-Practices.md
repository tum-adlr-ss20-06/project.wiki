# Best Practices for coding

If we are writing modular code for the project, it is important to structure it nicely. With this we can spare a lot of time during debugging and version controlling. If both of us follows a common best practice then we will know where the files are and we will write codes that the other can use immediately.

## Coding

I started to look into it again, how the packages and modules in python work. I did it, because I didn't understand, how to import functions from a script (modul) that is in a different directory (package/subpackage). 
Python searches for packages and modules in some folders, which are stored in `sys.path`. These paths include the default python paths, environment paths and the current directory of the script. I will just concentrate on the current directory for now, because that is where our written modules come in. 

This current directory is where the python script which we are running is. Python finds every package and module, which is under this directory. However, It cannot find packages for which it would have to step at least one step higher in the directory tree. This directory is the current root, anything above it can be considered as non-existing. If one would like to import a module which is above this current directory, one can augment the searching range by adding an other folder, under which python can search for modulers with `sys.path.append`. The only problem with this, that by this the portability of a code is ruined, since if I add a path on my computer to `sys.path` that will not help others. They will still not find the modules, because the directory tree on their computer surely is different.

To remedy this issue, I found that the following practice would be useful to follow:

* place most of the scripts under the `lib` directory. Under `lib` it can be useful to create some sub directories for the scripts which belong together according to some logic. (Of course we shouldn't create a new directory for every script, just follow a common sense)
* place an `__init__.py` file in every subdirectory where we write code. This will let python know, that this folder is a package, it contains modules.
* place any script files, which need to be escecuted in the root folder. (`project`). By this convention, we will know, that anything that is run will be run from this directory, and hence we can write all the importing in all the modules according to this. Also, since `project` is the root folder of the whole project, there are no files above it, so every module is accessible from this directory. 
* Use absolute importing everywhere. This means, that we import in every script as if it was run from the `project` directory. This will actually hold, since every executable script will be placed in this folder. The fact, that we have placed `__init__.py` files in every directory, where we have code, makes absolute importing easy and safe from the `project` folder. For example if I would like to import the `CAE` class anywhere (It does not matter, whether I import it in a script in `project` or in any module under `lib`), I will use: `from lib.cae.cae import CAE`.
* According to the previous two points, every debugging script should also be written in the `project` folder, and can not be just added to the end of a module after `if __name__ == '__main__'`. This might be a bit inconvenient, but I think it is not a very big sacrifice. 

To summarize it, the best practice can be in a couple of words: place the main scripts (executable scripts) into the root (`project`) folder, and everything else under `lib`, into a package. 

## Git

Since both of us is working on the same projects, and possibly sometimes on the same files, we should try to pay attention to correct version controlling to minimize the number of merge conflicts. For this I have found the following practice to be the best:

### Branching

It is worth it to create a branch for every smaller part of the project. After some feature is completely done, and is working, we can merge it back to master. 

### Merging

I think there are 2 cases in which we are going to use merging during this project:
* When we would like to merge master into our branch, because there are some new features pushed by someone else, which I need:
    * ```
      git add . && git commit -m "some commit message"
      git checkout master
      git pull
      git checkout my_branch
      git merge master
      ```

* When the other one has implemented something which is relevant for us on his/her branch.
    * It does not necessarily have to be a complete branch, it can be some function in an other branch.
    * If we realize, that we need something from an other branch, the best thing we can do is to merge that other branch into out own branch. 
    * For this first we will need commit our changes on out branch. Then we have to checkout master and pull origin/master (It is possible, that the branch was not even created the last time we pulled origin/master). Checkout the remote branch, which we would like to merge into our local branch. This will create a local branch from the remote branch. Checkout our branch. Merge the other branch into ours. Possibly solve some merge conflicts.
    * ```
      git add . && git commit -m "some commit message"
      git checkout master && git pull 
      git checkout branch_to_merge
      git checkout my_branch
      git merge branch_to_merge
      ```

* We are ready with our branch, and we would like to merge it into master.
    * The normal way is to first merge master into our branch, solve every merge conflicts, and then merge our branch into master. 
    * The merging of master into our branch is done in our local repository. The we push our branch again to the remote and there we merge our branch into origin/master with a pull request. 
    * Normally we create a pull request for our branch, then someone reviews our code, and then approves the pull request. I think for now, since our project is much smaller, we can carry out the approval our selves. 
    * In our local machine:
    * ```
      git add . && git commit -m "some commit message"
      git checkout master && git pull
      git checkout branch_to_merge
      git checkout my_branch
      git merge branch_to_merge
      ```
    * On github:
    * create a new pull request for our branch. Submit it. Open the pull request and merge it into master. You just have to click on some buttons for this, If you don't find them, let me know!

### Merge conflicts:

If there are no merge conflicts during merge, an automatic merging is carried out and a new commit is created for the merged state. In this we don't have to do anything, everything goes automatically. The new commit will be the last commit of the branch we merged into our branch.

Sometimes however there are merge conflicts, if both of us have modified the same file at the same point. In this case first a commit manager pops up and we should type in a commit message, or just except the default one. Then git says, that there are merge conflicts which have to be resolved and after that we should commit the changes again by hand. It also says, which files have merge conflicts. 

To resolve a merge conflict we should open a file and find the conflicting parts. These are denoted by git in the following way. (Suppose we would like to merge other_branch into our branch) 

```
<<<<<<< HEAD
This is the code from your branch
=======
This is the code from other_branch
>>>>>>> other_branch
```

You can resolve a merge conflict by keeping either "your code" or the code form the other branch and delete all these strange signs. If all these crazy signs are deleted, git will know, that there are no merge conflicts.


