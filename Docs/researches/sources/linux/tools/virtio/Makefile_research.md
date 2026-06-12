# Research: sources/linux/tools/virtio/Makefile

## Purpose
Build orchestration for tools/virtio userspace tests and the vhost test module.

## Important APIs/data structures
Targets include `test`, `virtio_test`, `vringh_test`, `vhost_net_test`, `mod`, `oot-build`, `oot-clean`, and `clean`; helper macros probe compiler options.

Observed top-level signals: no additional top-level symbols beyond the file role.

## Control flow
The default target builds tests and module pieces. CFLAGS point at local stubs and shared kernel headers, vpath pulls C sources from driver trees, and optional OOT targets invoke an external kernel build tree.

## Dependencies
Depends on `make`, the C compiler, pthread support, local compatibility headers, and kernel virtio/vhost source files referenced by `vpath`.

## Integration points
This is the entry point for compiling the tools/virtio test programs and vhost test module against kernel code adapted for userspace.

## Risks
Warnings are promoted to errors, so host compiler changes can break the tool build. OOT targets are explicitly unsupported and sensitive to distro kernel drift.

## Test/build signals
Run `make -C sources/linux/tools/virtio test` or the default target; successful artifacts are `virtio_test`, `vringh_test`, and `vhost_net_test`.
