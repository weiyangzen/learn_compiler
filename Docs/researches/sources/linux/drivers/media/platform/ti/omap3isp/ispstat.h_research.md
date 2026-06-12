# Research: sources/linux/drivers/media/platform/ti/omap3isp/ispstat.h

## Purpose
`ispstat.h` defines the reusable OMAP3 ISP statistics core contract. It gives module-specific statistics engines a common buffer model, state machine, callback table, and exported helper API.

## Important APIs/Data Structures
`STAT_MAX_BUFS`, `STAT_NEVENTS`, and `STAT_BUF_*` constants define queue depth, event depth, and buffer-processing outcomes. `struct ispstat_buffer` stores an SG table, CPU/DMA addresses, timestamp, buffer size, frame number, configuration counter, and empty flag. `struct ispstat_ops` is the module callback table for validation, parameter storage, register setup, enable/disable, busy checks, and optional buffer processing. `enum ispstat_state_t` defines disabled/enabling/enabled/disabling/suspended states. `struct ispstat` holds V4L2 subdev state, locks, configuration flags, DMA channel, event type, buffers, and active/locked buffer pointers.

## Control Flow
The header describes the state transitions consumed by `ispstat.c`: userspace configures parameters, enable requests move the state to enabling, frame-sync performs the actual hardware enable, interrupts process buffers and rearm hardware, and request-statistics calls lock and copy the oldest valid buffer to userspace.

## Dependencies
It includes Linux type definitions, the public OMAP3 ISP userspace API header, V4L2 event definitions, and local `isp.h`/`ispvideo.h`. It forward-declares `struct dma_chan` and relies on media/V4L2 subdevice types supplied by the included local headers.

## Integration Points
Statistics engines embed or initialize `struct ispstat` and provide `struct ispstat_ops`. The ISP interrupt path calls frame-sync, DMA ISR, statistics ISR, and SBL-overflow helpers declared here. Userspace-facing subdevice code uses the config, enable, stream, event, and request-statistics functions.

## Risks
The callback contract is strict: validators may adjust requested buffer size, `set_params` must keep private buffer size accurate, and `setup_regs` must program the active buffer expected by the common layer. `locked_buf` and `active_buf` ownership is central to safe user-copy and ISR reuse. State values are shared between ioctl, stream, suspend, and IRQ contexts.

## Test/Build Signals
Compilation of all statistics modules is the direct build signal. Runtime evidence comes from event subscription, statistics requests, stream enable/disable, suspend/resume, DMA and non-DMA statistics paths, and recovery from buffer errors or SBL overflow.
