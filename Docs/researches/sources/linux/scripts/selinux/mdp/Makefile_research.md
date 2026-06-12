# Research: sources/linux/scripts/selinux/mdp/Makefile

## Purpose
This Makefile builds the SELinux dummy policy generator as a host program.

## Important APIs/Data Structures
It declares `hostprogs-always-y += mdp`, adds include paths for generated and source SELinux headers through `HOST_EXTRACFLAGS`, and marks `policy.*` and `file_contexts` as clean files.

## Control Flow
Kbuild compiles `mdp.c` as a host utility whenever this directory is visited, using the extra include paths to find class maps and generated configuration headers.

## Dependencies
It depends on Kbuild host-program support, `$(srctree)/include`, `security/selinux/include`, and `$(objtree)/include`.

## Integration Points
The built `mdp` binary is used by `install_policy.sh` to emit a dummy SELinux policy and file contexts.

## Risks
Wrong include paths can make the generated policy drift from the kernel's actual SELinux class and config definitions.

## Test/Build Signals
The direct signal is successful host build of `mdp`. `make clean` should remove generated `policy.*` and `file_contexts`.
