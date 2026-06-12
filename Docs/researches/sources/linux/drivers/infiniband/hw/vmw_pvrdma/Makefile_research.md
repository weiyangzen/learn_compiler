# Research: sources/linux/drivers/infiniband/hw/vmw_pvrdma/Makefile

## Purpose
This Makefile wires the VMware PVRDMA driver into the kernel build and lists all object files that form the composite `vmw_pvrdma` module.

## Important APIs/Data Structures
The build target is `obj-$(CONFIG_INFINIBAND_VMWARE_PVRDMA) += vmw_pvrdma.o`. The composite object list is `pvrdma_cmd.o`, `pvrdma_cq.o`, `pvrdma_doorbell.o`, `pvrdma_main.o`, `pvrdma_misc.o`, `pvrdma_mr.o`, `pvrdma_qp.o`, `pvrdma_srq.o`, and `pvrdma_verbs.o`.

## Control Flow
There is no runtime flow. Kbuild compiles each listed source and links them into `vmw_pvrdma.o` when the Kconfig symbol is enabled.

## Dependencies
It depends on the Kconfig symbol and normal kernel RDMA, PCI, and networking headers included by the listed source files.

## Integration Points
The object list is the integration map for the driver: command transport, queues, doorbells, PCI probe/remove, page-directory utilities, memory regions, queue pairs, SRQs, and generic verbs all link into one driver.

## Risks
Adding a new source file without updating this list leaves symbols undefined or code unused. Removing an object can break function declarations from `pvrdma.h`/`pvrdma_verbs.h`.

## Test/Build Signals
A successful kernel or module build with `CONFIG_INFINIBAND_VMWARE_PVRDMA=m` is the main signal. Link errors would identify missing objects or stale prototypes.
