# Research: sources/linux/drivers/media/platform/st/sti/bdisp/bdisp.h

## Purpose
This header defines the shared BDISP driver model used by the V4L2 frontend, hardware programming layer, and debugfs/performance code.

## Important APIs/data structures
Key data structures are `struct bdisp_ctrls`, `struct bdisp_fmt`, `struct bdisp_frame`, `struct bdisp_request`, `struct bdisp_ctx`, `struct bdisp_m2m_device`, `struct bdisp_dbg`, and `struct bdisp_dev`. Constants define the driver name and maximum node count for two output planes and two vertical strides. The exported prototypes cover hardware node/filter allocation, reset, IRQ clear, job update, debugfs creation/removal, and performance timing.

## Control flow
There is no executable flow in this header. It establishes ownership: `bdisp_dev` is the probed platform device, `bdisp_ctx` is per file handle, `bdisp_frame` carries negotiated source/destination state, and `bdisp_request` snapshots a job for hardware/debug use.

## Dependencies
The header includes Linux clock, ktime, platform, spinlock, V4L2 controls/device/mem2mem, and vb2 DMA-contig definitions. It refers to `struct bdisp_node`, which is defined by the register header in implementation files.

## Integration points
`bdisp-v4l2.c` fills contexts, frames, controls, and device state; `bdisp-hw.c` consumes the context and request data to build nodes; debug code uses `bdisp_dbg`; platform PM and IRQ code use `bdisp_dev` clock/register/workqueue fields.

## Risks
Because this header is the shared contract, field meaning drift can break multiple layers. The `MAX_NB_NODE` limit must remain aligned with hardware splitting logic. DMA addresses in `bdisp_frame` and node pointers in `bdisp_ctx` must be initialized before hardware submission.

## Test/build signals
Compilation of the BDISP module validates structure visibility across C files. Runtime health depends on contexts opening, controls initializing, nodes allocating, debug/perf fields updating, and hardware jobs using the same frame/request interpretation across frontend and backend.
