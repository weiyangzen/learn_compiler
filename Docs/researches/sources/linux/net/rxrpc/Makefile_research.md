# Research: sources/linux/net/rxrpc/Makefile

## Purpose
This Makefile describes the object composition for the AF_RXRPC protocol module and the optional rxperf test service. It maps Kconfig symbols to compiled source files.

## Important APIs and Data Structures
- `obj-$(CONFIG_AF_RXRPC) += rxrpc.o` builds the main protocol object.
- `rxrpc-y` lists the core implementation files, including socket family entry, call/connection state, input/output, security, peer/local objects, and utility code.
- `rxrpc-$(CONFIG_PROC_FS)`, `rxrpc-$(CONFIG_RXKAD)`, `rxrpc-$(CONFIG_SYSCTL)`, and `rxrpc-$(CONFIG_RXGK)` add optional feature objects.
- `obj-$(CONFIG_RXPERF) += rxperf.o` builds the test service.

## Control Flow
Kbuild concatenates the core object list and optional object fragments into `rxrpc.o` according to configuration. Optional RxGK adds three objects; optional RXKAD and sysctl/proc support add one object each. Rxperf is a separate object controlled by its own symbol.

## Dependencies
The file depends on Kbuild conventions and symbols declared in `Kconfig`. The object list assumes shared internal declarations in RxRPC headers and that `af_rxrpc.o` provides module init/exit for the combined object.

## Integration Points
`af_rxrpc.c` is the socket-family and module lifecycle entry point for the object list. Other listed files implement the helpers that `af_rxrpc.c` calls, such as security initialization, net namespace operations, sendmsg/recvmsg, and sysctl/proc support.

## Risks
Missing an object from `rxrpc-y` can produce link failures or runtime feature gaps. Optional security objects must align with Kconfig-selected crypto dependencies. Since `rxperf.o` is separate, tests using it must ensure both AF_RXRPC and RXPERF are configured as needed.

## Test and Build Signals
Build signals include successful `rxrpc.o` linkage under different feature combinations and separate `rxperf.o` generation when selected. Link errors often reveal mismatches between optional Kconfig symbols and function references in core files.
