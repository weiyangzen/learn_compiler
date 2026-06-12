# Research: sources/linux/net/phonet/Makefile

## Purpose

The Phonet Makefile maps `CONFIG_PHONET` to the built objects that implement the Phonet protocol family and pipe endpoint support.

## Important APIs and Data Structures

The file defines two composite objects behind `obj-$(CONFIG_PHONET)`: `phonet.o` and `pn_pep.o`. `phonet-y` consists of `pn_dev.o`, `pn_netlink.o`, `socket.o`, `datagram.o`, `sysctl.o`, and `af_phonet.o`. `pn_pep-y` consists of `pep.o` and `pep-gprs.o`.

## Control Flow

There is no runtime control flow. During kbuild, the composite object lists determine link membership. The core `phonet.o` contains family registration, device/address/route state, datagram protocol support, sysctl, and socket operations. `pn_pep.o` contains the pipe endpoint protocol and GPRS netdevice adapter.

## Dependencies

The Makefile depends only on `CONFIG_PHONET`. Object-level dependencies are implied by the source files: the core object must provide symbols such as `phonet_proto_register()`, `pn_skb_send()`, `phonet_stream_ops`, and socket/resource helpers used by the pipe endpoint object.

## Integration Points

When `CONFIG_PHONET=m`, kbuild emits loadable Phonet modules from these composite objects. The split lets `af_phonet.c` request/load protocol-specific modules by `PF_PHONET` protocol alias while still sharing common socket and device infrastructure.

## Risks

The main risk is object ordering or grouping drift. Core symbols used by `pep.o` and `pep-gprs.o` must be exported or linked appropriately, and initcall/module aliases must remain consistent with the split. Missing any core object from `phonet-y` would break runtime registration or leave partially functional sockets.

## Test and Build Signals

Build signals are successful compilation for built-in and module configurations and clean `modpost` symbol resolution. Runtime signals include loading `phonet` and `pn_pep`, registering datagram and pipe protocols, and unloading without unresolved references or lingering rtnetlink/netdevice/proc/sysctl registrations.
