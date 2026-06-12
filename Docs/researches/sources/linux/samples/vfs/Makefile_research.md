# Research: sources/linux/samples/vfs/Makefile

## Purpose
This Kbuild makefile declares the VFS sample user programs that should be built whenever the sample directory is requested.

## Important APIs/data structures
It uses `userprogs-always-y` to list `test-fsmount`, `test-statx`, `mountinfo`, and `test-list-all-mounts`. It appends include paths to `userccflags` for selftest helpers and generated UAPI headers.

## Control flow
The file has no executable shell flow of its own. During `scripts/Makefile.build`, `userprogs-always-y` is folded into `userprogs` and `always-y`, which then causes `scripts/Makefile.userprogs` to compile the C files into userspace binaries.

## Dependencies
It depends on Kbuild user program support and on headers under `tools/testing/selftests/` and `usr/include`.

## Integration points
This is the build declaration for all listed VFS samples in the same directory and feeds the generic user program build machinery.

## Risks
The samples use recent syscall and ioctl definitions, so the include path to generated UAPI headers is important. Missing selftest headers can break `test-list-all-mounts`.

## Test/build signals
`make samples/vfs/` or a broader samples build should produce the four binaries listed in `userprogs-always-y`.
