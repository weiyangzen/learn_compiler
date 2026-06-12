# Research: sources/linux/samples/watch_queue/Makefile

## Purpose
This Kbuild makefile declares the watch queue userspace sample binary.

## Important APIs/data structures
It adds `watch_test` to `userprogs-always-y` and appends `-I usr/include` to `userccflags` so generated UAPI headers are visible.

## Control flow
Kbuild's generic sample build logic folds `userprogs-always-y` into `userprogs` and `always-y`; `scripts/Makefile.userprogs` then compiles `watch_test.c`.

## Dependencies
It depends on Kbuild user program support and generated headers containing `linux/watch_queue.h`, `linux/keyctl.h`, and syscall constants.

## Integration points
The file is the build connection between `samples/watch_queue/watch_test.c` and the generic user program compiler rules.

## Risks
If generated UAPI headers are absent or stale, the sample may not compile against host libc alone.

## Test/build signals
A samples build should produce the `watch_test` executable in the object tree.
