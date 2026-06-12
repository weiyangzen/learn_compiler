# Research: sources/linux/drivers/staging/most/dim2/hal.h

## Purpose
This header declares the DIM2 HAL interface between the Linux MOST DIM2 driver and the low-level MediaLB hardware implementation.

## Important APIs and Data Structures
`enum mlb_clk_speed` enumerates hardware MediaLB clock rates from 256FS through 8192FS. `struct dim_ch_state` reports enqueue readiness and completed buffer count. `struct int_ch_state` stores interrupt/task counters, indices, and buffering level. `struct dim_channel` stores channel address, DBR allocation, packet/subbuffer settings, and completed software-buffer count. The public API includes startup/shutdown, lock-state query, buffer normalization, control/async/isoc/sync channel init, destroy, IRQ service, channel service/state, DBR-space query, enqueue, detach, and error callback declaration.

## Control Flow
The Linux driver calls `dim_startup()` once during probe, initializes channels through `dim_init_*()` during MOST configure, enqueues DMA buffers with `dim_enqueue_buffer()`, calls interrupt service helpers from IRQ handlers, polls/serves channels via `dim_service_channel()` and `dim_get_channel_state()`, and calls `dim_shutdown()` on cleanup paths.

## Dependencies
The header depends on Linux integer/bool types and the DIM2 register layout from `reg.h`. It is implemented by `hal.c` and consumed by `dim2.c`.

## Integration Points
The API is the boundary that lets `dim2.c` remain mostly Linux/MOST-specific while `hal.c` owns hardware table programming. Error reporting crosses back through `dimcb_on_error()`.

## Risks
The API uses small integer return codes rather than Linux `errno`, so callers must translate and log carefully. Buffer-size normalization must be used before init/enqueue to avoid hardware-invalid sizes. `struct dim_channel` is stateful and should not be copied after initialization.

## Test and Build Signals
Build signals include matching prototypes between `hal.h`, `hal.c`, and `dim2.c`. Runtime signals include valid clock-speed mapping, successful channel initialization for each MOST data type, ready/done state transitions after interrupts, and DBR space accounting consistent with submitted MBO sizes.
