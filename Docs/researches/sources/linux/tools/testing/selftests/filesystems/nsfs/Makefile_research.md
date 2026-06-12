# Research: sources/linux/tools/testing/selftests/filesystems/nsfs/Makefile

## Purpose
This Makefile builds nsfs selftests for owner, pid namespace parent, and mount namespace iteration ioctls.

## Important APIs/Data Structures
It declares `TEST_GEN_PROGS := owner pidns iterate_mntns` and sets `CFLAGS := -Wall -Werror`.

## Control Flow
The selftests `../../lib.mk` handles compilation and install/run integration. There are no custom build rules.

## Dependencies
It depends on kernel namespace ioctl headers available through system includes and a warning-clean compiler build.

## Integration Points
The three binaries exercise nsfs ioctls on `/proc/<pid>/ns/*` descriptors.

## Risks
`-Werror` makes compiler or header warning changes build-breaking. Runtime requires namespace creation permissions.

## Test/Build Signals
Successful build emits `owner`, `pidns`, and `iterate_mntns`; each binary reports success through exit status or kselftest harness output.
