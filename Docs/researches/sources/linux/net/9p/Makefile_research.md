# Research: sources/linux/net/9p/Makefile

## Purpose
This Makefile composes the core 9P network module and optional transport modules.

## Important APIs/data structures
- `9pnet.o` consists of `mod.o`, `client.o`, `error.o`, `protocol.o`, and `trans_common.o`.
- Optional module aggregates include `9pnet_fd.o`, `9pnet_virtio.o`, `9pnet_xen.o`, `9pnet_rdma.o`, and `9pnet_usbg.o`.

## Control flow
Kbuild uses `obj-$(CONFIG_NET_9P*)` assignments to include the core stack and transport-specific object aggregates according to configuration.

## Dependencies
The file depends on Kconfig symbols for core 9P and each transport. Transport source files outside this work item are referenced but not researched here.

## Integration points
`mod.c` provides dynamic transport registration used by transport modules. The core object list contains the client API, protocol codec, error translation, and common page-release helper.

## Risks
The core module must include all objects needed by exported symbols used by v9fs and transports. Missing a transport object in the aggregate breaks runtime transport selection or module autoloading.

## Test/build signals
Build matrix tests should confirm `9pnet` and selected `9pnet_*` modules are produced. Symbol resolution should cover client APIs, protocol helpers, transport registration, and `p9_release_pages()`.
