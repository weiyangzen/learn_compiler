# Research: sources/linux/drivers/s390/cio/device_ops.c

## Purpose
`device_ops.c` provides the exported CCW device operation API used by s390 device drivers. It wraps channel-program start, halt, clear, resume, transport-mode start, metadata queries, path/CHPID helpers, network-subchannel operations, and device DMA pool allocation.

## Important APIs and Data Structures
- Exports option APIs: `ccw_device_set_options_mask()`, `ccw_device_set_options()`, `ccw_device_clear_options()`.
- Exports I/O APIs: `ccw_device_start*()`, `ccw_device_halt()`, `ccw_device_clear()`, `ccw_device_resume()`, and transport-mode `ccw_device_tm_start*()`, `ccw_device_tm_intrg()`.
- Exports query helpers: `ccw_device_get_ciw()`, `ccw_device_get_path_mask()`, `ccw_device_get_id()`, `ccw_device_get_schid()`, CSS/IID/CHPID/CHID helpers, and channel-path descriptor/string helpers.
- Uses `struct ccw_device_private` state, options, flags, path masks, and DMA pool.

## Control Flow
- Start APIs validate subchannel/device state, optionally queue fake IRBs during verification, set CIO options, constrain requested path masks to verified `sch->lpm`, and issue `cio_start_key()` or `cio_tm_start_key()`.
- Halt/clear/resume validate enabled subchannel and online/W4SENSE state before issuing `cio_halt()`, `cio_clear()`, or `cio_resume()`.
- Transport-mode wrappers mirror command-mode state and timeout handling, using `FAKE_TM_IRB` while verification is active.
- Metadata helpers read Sense-ID CIWs, SCHIB fields, channel-path descriptors, and CHSC-derived path information.

## Dependencies
- Depends on `cio_*` low-level operations, `chsc`/`chp` helpers, FCX types, the device FSM for fake completion and verification events, and `cio_gp_dma_free()`/`__cio_gp_dma_zalloc()`.
- Uses exported kernel symbols extensively because higher-level drivers link against this API surface.

## Integration Points
- QDIO uses `ccw_device_get_ciw()`, `ccw_device_start()`, `ccw_device_halt()`, `ccw_device_clear()`, and `ccw_device_get_schid()`.
- CCW device drivers use the start/halt/clear/resume APIs as their primary I/O control plane.
- Network and channel-path consumers use `ccw_device_pnso()`, CHPID/CHID helpers, descriptors, and utility strings.

## Risks
- APIs require interrupts disabled and the CCW device lock held for many I/O operations; callers that violate context rules can race the FSM.
- Fake IRB behavior during verification can only track one deferred I/O, so concurrent starts may see `-EBUSY`.
- Path-mask filtering can turn caller-specified masks into `-EACCES`; consumers need to handle path loss and verification-triggered retries.
- Query helpers often assume a valid parent subchannel and stable SCHIB data.

## Test/Build Signals
- Build signals include many `EXPORT_SYMBOL`/`EXPORT_SYMBOL_GPL` references that must match declarations in public s390 headers.
- Runtime tests should exercise command-mode and transport-mode start, timeout setup, fake IRB path, invalid state returns, CIW lookup, DMA allocation/free, and path metadata queries.
- Integration tests should include QDIO establish/activate, path verification during active I/O, and no-path `-EACCES` recovery.
