# Research: sources/linux/drivers/net/ethernet/chelsio/libcxgb/Makefile

## Purpose
This Makefile builds the Chelsio common library object used by Chelsio protocol offload drivers.

## Important APIs/Data Structures
- `ccflags-y := -I $(src)/../cxgb4` exposes the core Chelsio Ethernet driver headers.
- `obj-$(CONFIG_CHELSIO_LIB) += libcxgb.o` gates the common library on `CONFIG_CHELSIO_LIB`.
- `libcxgb-y := libcxgb_ppm.o libcxgb_cm.o` links the pagepod manager and connection-manager helpers.

## Control Flow
Kbuild compiles this library only when the Chelsio library config is enabled. The composite object links helper symbols exported by the two C files.

## Dependencies
The library depends on `cxgb4` headers and the kernel config that selects or enables `CONFIG_CHELSIO_LIB`.

## Integration Points
The resulting object exports helper APIs for Chelsio iSCSI/RDMA-style DDP pagepod management and common connection-management tasks such as route lookup and CPL tuple parsing.

## Risks
If the include path or object list is wrong, users of exported `cxgbi_*` or `cxgb_*` helpers will fail to compile or link. This file does not encode dependencies on consumers; those must be handled by Kconfig.

## Test/Build Signals
Successful `CONFIG_CHELSIO_LIB=m` builds should produce the common library with `libcxgb_ppm.o` and `libcxgb_cm.o`. Symbol export availability is the main integration signal.
