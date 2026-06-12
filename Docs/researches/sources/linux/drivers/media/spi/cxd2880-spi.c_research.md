# Research: sources/linux/drivers/media/spi/cxd2880-spi.c

## Purpose
This SPI driver adapts the Sony CXD2880 DVB-T2/T tuner/demodulator frontend to the Linux DVB stack. It handles SPI register access, transport-stream reads, PID filter programming, DVB adapter/frontend/demux registration, and feed-driven TS reader thread lifecycle.

## Important APIs/data structures
`struct cxd2880_ts_buf_info` decodes TS buffer status. `struct cxd2880_pid_config` and `struct cxd2880_pid_filter_config` model the 32-entry PID filter. `struct cxd2880_dvb_spi` owns the DVB frontend, adapter, demux, dmxdev, frontend bridge, TS read thread, SPI device, SPI mutex, feed counters, optional regulator, TS buffer, and PID filter state.

Key functions include low-level SPI helpers, `cxd2880_set_pid_filter`, `cxd2880_update_pid_filter`, `cxd2880_ts_read`, `cxd2880_start_feed`, `cxd2880_stop_feed`, probe, remove, and `module_spi_driver` registration.

## Control flow
Probe allocates state, enables optional `vcc`, registers a DVB adapter, attaches the CXD2880 frontend via `dvb_attach(cxd2880_attach, ...)`, registers the frontend, initializes DVB demux and dmxdev, adds and connects the memory frontend, then reports successful attach.

When a demux feed starts, the driver updates PID filter hardware unless all-PID mode is active, allocates a DMA-capable TS buffer on the first feed, and starts `cxd2880_ts_read`. The thread clears the TS buffer, polls buffer info, reads large chunks immediately or smaller chunks after 500 ms, and pushes packets into `dvb_dmx_swfilter`. Stopping feeds removes PID entries, updates hardware filters, and stops the thread/free buffer when the last feed ends.

## Dependencies
The file depends on SPI core, optional regulators, kthreads, mutexes, DVB adapter/frontend/demux/dmxdev APIs, the CXD2880 frontend header and attach routine, and OF/SPI device ID matching.

## Integration points
It integrates with device tree through `sony,cxd2880`, with SPI modalias `cxd2880`, with the frontend implementation through `struct cxd2880_config`, and with userspace DVB through adapter, frontend, demux, and dmxdev registration.

## Risks
Feed counters and PID filter state are not visibly protected by a demux-level lock in this file, so concurrency expectations come from DVB core callbacks. Remove does not explicitly stop an active TS read thread; correctness depends on feeds being stopped before removal. The TS thread returns on SPI read errors, which can leave feed state active without a reader. Buffer reads cap chunk size at `MAX_TRANS_PKT`, but if `pkt_num` is not a multiple of that value, only the quotient chunks are read in the `> MAX_TRANS_PKT` branch.

## Test/build signals
Build is controlled by `CONFIG_CXD2880_SPI_DRV` and the Makefile include path. Runtime tests should cover regulator defer/enable paths, frontend attach failure unwinds, DVB demux registration/unwind, PID filter full and all-PID cases, start/stop feed transitions, TS thread error handling, packet delivery to `dvb_dmx_swfilter`, and SPI remove while idle and while feeds are active.
