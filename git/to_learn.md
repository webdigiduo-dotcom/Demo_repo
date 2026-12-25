Important Git terminology:
    Term	Meaning
    Repository (Repo)	Project tracked by Git
    Commit	A saved snapshot of changes
    Branch	Separate line of development
    Main	Primary branch
    Clone	Download an existing repository
    Push	Upload local commits to remote
    Pull	Fetch and integrate remote changes
    Fetch	Download remote updates without integrating
    Merge	Combine branches
    Conflict	When Git cannot automatically combine changes
    Staging	Selecting changes for the next commit
    Remote	A connection to an online repository
    HEAD	Reference to your current commit
    Origin	Common default name for a remote repository
    Fork	Your own GitHub copy of another repository
    Pull Request (PR)	Request to merge your changes into another branch

Remote repository commands:

git remote -v	View remote URLs
git remote add origin URL	Connect remote repository
git remote remove origin	Remove remote connection
git remote set-url origin URL	Change remote URL
git fetch	Download remote updates
git pull	Fetch and integrate changes
git push	Upload commits
git push -u origin main	Push and set upstream
git push origin branch-name	Push a specific branch
git push --delete origin branch-name	Delete remote branch


Remote & Local should be in syc always