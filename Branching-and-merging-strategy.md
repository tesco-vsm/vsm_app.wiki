Repositories under Tesco VSM organization work as the central "truth" repository named **origin**. Each member pulls and pushes to the origin. Since we are a small team, each member uses the feature branches to add new code and push to **origin** repo instead of their forks as this reduces the complexity of our git-flow. We use protected branches for our main branches to protect any irrevocable changes by team members.

### **The main branches**
Origin repo holds two main long-lived (essentially infinite) branches named **master** and **develop**. The source code of _HEAD_ in the **origin/master** branch should always be the most stable and production-ready. Every commit on the master branch is essentially the next release, so we tag them with next release tag and roll out to the production server. The **origin/develop** branch works as an intermediate branch where new features will be added until it's in a stable state for the next release and merge to master.

### **The supporting branches**
One can use different types of supporting branches, some of them are
1. Feature branch
2. Release branch
3. Hotfix branch

Since this is a small project, we mostly work with feature branches. A feature branch must branch off from develop and merged back into develop branch once the work for that feature is done.

When starting work on a new feature, branch off from develop branch.

`git checkout -b myNewFeature develop`

Edit/Add relevant files and code, stage them, commit the changes with a small but descriptive commit message.

`git status` _(check the status of staged and unstaged files for the next commit)_

`git add editedfile.cpp` or `git add .` _(to stage every unstaged file)_

`git commit -m "descriptive commit msg"` _(to commit all staged files)_

`git commit --amend` _(to combine the last commit with currently staged files or change last commit message)_

**Note: Do not amend public commits**

Once Finished with the work on the local branch, one ends up with several commits out of which some may be small/irrelevant commits. So several commits can be squashed into a single commit before pushing it to the remote branch. Do squashing only if necessary and confident as this changes commit history.

For squashing last 3 commits into one.

`git rebase -i HEAD~3`

`-i` stands for interactive mode. Replace 'pick' with 'squash' to squash those commits into one before them.
 
After finalizing the commits, push to the origin

`git push origin myNewFeature`

Create a pull request from GitHub to merge it back to develop. Since develop branch is a protected branch, the new feature will only be able to merge once it passes CI and reviewed by some other member.

It may happen that develop branch moves some commits ahead while working on a feature. Keep your feature branch up to date by rebasing to current _HEAD_ of **origin/develop**.

`git checkout develop`

`git pull --rebase` _(to update you local develop branch)_

`git checkout myNewFeature`

`git rebase --committer-date-is-author-date develop` _(rebase your work on updated develop branch)_

**Note: Do not rebase commits that exist outside your repository as people may have based work on them.**










