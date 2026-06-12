# Research: sources/linux/include/net/hwbm.h

## Purpose
Defines the hardware buffer manager pool interface used by drivers that manage reusable packet buffers.

## Important APIs/Data Structures
`struct hwbm_pool` stores pool capacity, buffer fragment size, current buffer count, constructor callback, mutex protecting `buf_num`, and private driver data. APIs are `hwbm_buf_free()`, `hwbm_pool_refill()`, and `hwbm_pool_add()`, with no-op stubs when `CONFIG_HWBM` is disabled.

## Control Flow
Drivers configure a pool, optionally add or refill buffers, and return buffers via `hwbm_buf_free()`. The constructor is called during allocation to let driver-specific setup occur.

## Dependencies
Depends on mutex support and GFP allocation flags for the function declarations.

## Integration Points
Integrates network drivers with hardware-backed or driver-managed receive buffer pools. The fallback stubs let drivers compile without HWBM support if they tolerate disabled behavior.

## Risks
The disabled stubs report success for refill/add and do nothing on free, so callers must ensure this is acceptable under their config. Buffer count updates require `buf_lock` discipline in the implementation.

## Test/Build Signals
Signals include builds with and without `CONFIG_HWBM`, pool refill/add behavior, constructor error handling, buffer counter consistency, and driver teardown without leaked buffers.
