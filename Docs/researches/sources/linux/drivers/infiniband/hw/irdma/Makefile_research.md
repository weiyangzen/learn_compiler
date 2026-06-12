# Research: sources/linux/drivers/infiniband/hw/irdma/Makefile

## Purpose
The `irdma` Makefile defines how the Intel RDMA driver is built from its component object files when `CONFIG_INFINIBAND_IRDMA` is enabled.

## Important APIs/Data Structures
The key build variables are `obj-$(CONFIG_INFINIBAND_IRDMA) += irdma.o` and `irdma-objs := ...`. The aggregate module includes `cm.o`, hardware/control objects, provider-interface objects, main/device code, PBLE/PUDA/trace/verbs/utility/work-scheduler objects, and virtchnl support. `CFLAGS_trace.o = -I$(src)` adds the source directory to trace object include search paths.

## Control Flow
Kbuild control is straightforward: the Kconfig symbol decides whether `irdma.o` participates in the build. Kbuild links every object listed in `irdma-objs` into the aggregate `irdma.o`. `cm.o` is the object produced from `cm.c`, so the connection-manager implementation is always part of the driver when the module is enabled.

## Dependencies
This file depends on Kbuild conventions and the `INFINIBAND_IRDMA` Kconfig symbol. The object list shows internal compile/link dependencies across CM, control, hardware, user verbs, trace, and Ethernet-provider integration files.

## Integration Points
`cm.c` and `cm.h` integrate with the rest of the driver through this aggregate object list. Trace compilation receives a local include path, suggesting trace definitions are consumed by generated trace code. The Makefile is the build bridge between the source tree and the module selected by Kconfig.

## Risks
Object list drift is the main risk: a new source file with referenced symbols must be added here, and a removed/renamed source file will break the build. The list includes multiple hardware/provider variants, so ordering and symbol uniqueness matter at link time. Trailing continuation syntax must remain valid for Kbuild parsing.

## Test/Build Signals
Build validation is enabling `CONFIG_INFINIBAND_IRDMA` and confirming all listed objects compile and link into `irdma.o`. A focused signal for this work item is that `cm.o` is included and resolves its references to PUDA, verbs, QP, ARP, qhash, and trace helpers from the other listed objects.
