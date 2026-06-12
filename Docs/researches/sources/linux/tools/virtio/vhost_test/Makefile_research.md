# Research: sources/linux/tools/virtio/vhost_test/Makefile

## Purpose
Kbuild fragment for the tools/virtio vhost test module.

## Important APIs/data structures
Declares module object composition for the vhost test build.

Observed top-level signals: no additional top-level symbols beyond the file role.

## Control flow
Invoked by the parent Makefile with `M=.../vhost_test` to build as a kernel module subtree.

## Dependencies
Depends on kernel kbuild and source files included by this module directory.

## Integration points
Used by `make mod` and unsupported OOT flows in tools/virtio.

## Risks
Only works when invoked with the expected KCFLAGS/include paths from the parent Makefile.

## Test/build signals
Parent `make mod` should create vhost_test module artifacts.
