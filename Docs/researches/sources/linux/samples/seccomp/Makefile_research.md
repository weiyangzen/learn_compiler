# Research: sources/linux/samples/seccomp/Makefile

## Purpose
Build seccomp sample user programs.

## Important APIs/Data Structures
Uses `userprogs-always-y` for `bpf-fancy`, `dropper`, `bpf-direct`, and `user-trap`; `bpf-fancy-objs` links `bpf-helper.o`; `userccflags` adds `usr/include`.

## Control Flow
Kbuild compiles the listed user programs whenever this samples directory is built.

## Dependencies
Depends on the kernel user-program sample build rules and exported UAPI headers.

## Integration Points
Connects seccomp C examples to the userprog build pipeline.

## Risks
Build success does not imply the running kernel supports all demonstrated seccomp features.

## Test/Build Signals
Successful build emits the four user-space executables.
