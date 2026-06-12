# Research: sources/linux/scripts/selinux/Makefile

## Purpose
This Makefile includes the SELinux `mdp` host-tool subdirectory in the scripts build.

## Important APIs/Data Structures
The only build variable is `subdir-y := mdp`, plus the SPDX identifier.

## Control Flow
Kbuild reads this file and descends into `scripts/selinux/mdp` when building script subdirectories.

## Dependencies
It depends on Kbuild's `subdir-y` convention and the sibling `mdp/Makefile`.

## Integration Points
It connects the top-level scripts SELinux directory to the dummy policy generator host program.

## Risks
Removing or renaming the subdirectory entry would orphan the `mdp` host tool from normal builds.

## Test/Build Signals
The build signal is that Kbuild visits `scripts/selinux/mdp` and can build the `mdp` host program.
