# Research: sources/linux/drivers/infiniband/sw/rdmavt/Makefile

## Purpose
This Makefile builds the rdmavt shared verbs transport library as a composite object. It lists the component source files that implement common AH, CQ, MAD, multicast, mmap, MR, PD, QP, RC, SRQ, and tracing support.

## Important APIs/Data Structures
The primary rules are `obj-$(CONFIG_INFINIBAND_RDMAVT) += rdmavt.o` and `rdmavt-y := vt.o ah.o cq.o mad.o mcast.o mmap.o mr.o pd.o qp.o rc.o srq.o trace.o`. It also adds `CFLAGS_trace.o = -I$(src)`.

## Control Flow
There is no runtime flow. Kbuild compiles the listed objects and links them into `rdmavt.o` when configured.

## Dependencies
It depends on `CONFIG_INFINIBAND_RDMAVT` and on headers exported by the RDMA core and local rdmavt directory. The trace include path supports local generated/trace headers.

## Integration Points
The object list shows how the requested files integrate with unlisted rdmavt pieces such as `vt.c`, `qp.c`, `rc.c`, `srq.c`, and trace support.

## Risks
Leaving a component out of `rdmavt-y` can cause missing symbol failures or disabled functionality. Trace include path changes can break tracepoint compilation.

## Test/Build Signals
A successful `rdmavt.o` link is the main signal. Enabling rdmavt should compile the requested object files plus the rest of the composite list.
