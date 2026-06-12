# Research: sources/linux/kernel/futex/Makefile

## Purpose
This Makefile builds the split futex subsystem objects. It keeps futex code in a dedicated directory while still linking the core implementation into the kernel.

## Important APIs/Data Structures
- `CONTEXT_ANALYSIS := y` enables sparse context analysis for lock annotations in this directory.
- `obj-y += core.o syscalls.o pi.o requeue.o waitwake.o` links all futex implementation units unconditionally when this directory is built.

## Control Flow
There is no runtime control flow in the Makefile. The build system compiles and links `core.o`, `syscalls.o`, `pi.o`, `requeue.o`, and `waitwake.o` as one futex subsystem, with feature-specific code inside the C files selected by `CONFIG_*` guards.

## Dependencies
The Makefile depends on kbuild conventions and on each listed C file providing symbols declared in `futex.h`. The `CONTEXT_ANALYSIS` setting depends on source annotations such as `__acquires`, `__releases`, and lock guard classes in futex code.

## Integration Points
- `core.o` provides hash/key, robust-list cleanup, private-hash, and initialization support.
- `syscalls.o` exposes the legacy and futex2 syscall front ends.
- `pi.o`, `requeue.o`, and `waitwake.o` provide specialized operations called through `syscalls.o` and declared by `futex.h`.

## Risks
- Removing any object breaks cross-file symbol resolution because the split files are tightly coupled through `futex.h`.
- Lock-context annotations are important for futex correctness; disabling context analysis would reduce build-time detection of locking mistakes.

## Test/Build Signals
- A successful kernel build should compile all five objects and sparse/context analysis should not report lock acquire/release mismatches in this directory.
