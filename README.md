# Instructions

## Install GNU Stow

For symlink creation, I am using [GNU Stow](https://www.gnu.org/software/stow/). Install it with your system's default package manager.

## Creating symlinks

To apply this configuration, pull this repository down into your home (`~`) directory.
Then enter the repository directory and create symlinks to the whole content:
```bash
> stow .
```

Make sure that these configuration files are not present in your home directory before running the command (otherwise, Stow **will not create** all symlinks).
