# Research: sources/linux/net/qrtr/Makefile

## Purpose
Maps QRTR Kconfig symbols to core and transport object files. It defines how the AF_QIPCRTR protocol, nameservice, and endpoint drivers are linked.

## Important APIs/Data Structures
- `obj-$(CONFIG_QRTR) += qrtr.o` builds the core module or built-in object.
- `qrtr-y := af_qrtr.o ns.o` combines the socket/routing core and nameservice.
- `qrtr-smd-y := smd.o`, `qrtr-tun-y := tun.o`, and `qrtr-mhi-y := mhi.o` define transport module contents.

## Control Flow
Kbuild evaluates the `obj-*` variables from selected configuration symbols. The core object always includes `af_qrtr.o` and `ns.o`. Each optional transport is compiled into a small module/object containing only its adapter source.

## Dependencies
Depends on the Kconfig symbols in `sources/linux/net/qrtr/Kconfig`, Kbuild composite object handling, and exported symbols from the QRTR core for transport modules.

## Integration Points
Controls the module boundaries that users see as `qrtr`, `qrtr-smd`, `qrtr-tun`, and `qrtr-mhi`. The core object exports `qrtr_endpoint_register()`, `qrtr_endpoint_unregister()`, `qrtr_endpoint_post()`, `qrtr_ns_init()`, and `qrtr_ns_remove()` for these transport modules.

## Risks
Because the nameservice is linked into the core object, failures in `ns.o` init/remove affect the AF_QIPCRTR module as a whole. Transport modules must not depend on non-exported internals from `af_qrtr.o`.

## Test/Build Signals
Build signals are successful modular and built-in builds for all QRTR symbol combinations, correct module dependency generation from exported symbols, and no unresolved references when each optional transport is built alone with the core.
