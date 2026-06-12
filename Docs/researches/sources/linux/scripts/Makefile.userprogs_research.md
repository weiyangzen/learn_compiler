# Research: sources/linux/scripts/Makefile.userprogs

## Purpose
`Makefile.userprogs` implements generic rules for building userspace sample/helper programs inside the kernel tree.

## Important APIs/data structures
It classifies `userprogs` into single-source C programs and multi-object programs, uses `userccflags`, `userldflags`, `KBUILD_USERCFLAGS`, `KBUILD_USERLDFLAGS`, and `USERLDLIBS_*`, and appends outputs/intermediates to `targets`.

## Control flow
Included from `Makefile.build` when `userprogs` is non-empty, it derives program and object paths, compiles userspace objects with user flags, links executables, and sets dependencies for multi-object programs.

## Dependencies
It depends on host/user C compiler variables, generated UAPI include paths supplied by directory makefiles, and Kbuild dependency macros.

## Integration points
Sample directories such as `samples/vfs`, `samples/watch_queue`, and `samples/watchdog` declare `userprogs-always-y`; this file builds them.

## Risks
Userspace programs must not inherit kernel-only C flags. Missing UAPI include paths can make new syscall samples fail against older libc headers.

## Test/build signals
Sample builds should produce requested executables and any object intermediates with `.cmd` dependency tracking.
