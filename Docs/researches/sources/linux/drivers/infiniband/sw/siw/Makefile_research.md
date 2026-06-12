# Research: sources/linux/drivers/infiniband/sw/siw/Makefile

## Purpose
`siw/Makefile` lists the objects that compose the SIW software iWARP driver when `CONFIG_RDMA_SIW` is enabled.

## Important APIs/Data Structures
- `obj-$(CONFIG_RDMA_SIW) += siw.o` connects the Kconfig option to the composite object.
- `siw-y` lists component objects: connection management, CQ, main, memory, QP, TX, RX, and verbs implementation files.

## Control Flow
There is no runtime control flow. Kbuild compiles the listed `.o` files and links them into `siw.o` when the configuration symbol is active.

## Dependencies
The Makefile depends on Kbuild conventions and the source files listed in `siw-y`. The Kconfig file supplies the controlling symbol and dependency set.

## Integration Points
This build file is the bridge between `CONFIG_RDMA_SIW` and the SIW driver implementation. It ensures protocol, memory, queue pair, completion queue, connection manager, and verbs code are linked into one driver.

## Risks
Adding a source file without updating `siw-y` causes missing symbols or incomplete functionality. Removing or renaming files without updating this list breaks builds. Object order can matter if initialization sections or duplicate symbols are introduced.

## Test/Build Signals
The main signal is a successful kernel build with `CONFIG_RDMA_SIW=m` and `CONFIG_RDMA_SIW=y`. Link failures would reveal missing objects or unresolved dependencies.
