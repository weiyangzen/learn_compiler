# Research: sources/linux/drivers/staging/most/dim2/hal.c

## Purpose
This file implements the low-level DIM2 HAL for MediaLB hardware. It programs DIM2 control tables and registers, manages DBR memory, initializes channel types, starts buffers, services interrupts, and reports channel completion state to the Linux-facing driver.

## Important APIs and Data Structures
Internal structures include `struct async_tx_dbr` for async TX DBR tracking and `struct lld_global_vars_t` for global HAL state, base address, DBR map, and interrupt state. Public functions implement the `hal.h` API: startup/shutdown, lock-state query, buffer-size normalization, channel init/destroy, MLB/AHB interrupt service, channel service, state query, DBR-space query, enqueue, and buffer detach. Register helpers manipulate CT RAM entries such as CAT, CDT, ADT, and hardware DBR counters.

## Control Flow
`dim_startup()` validates the MMIO base and MediaLB clock, clears global state, configures DIM2, and marks the HAL initialized. Channel init validates channel address and packet/subbuffer sizes, allocates DBR space, configures CAT/CDT/ADT entries, and initializes software counters. `dim_enqueue_buffer()` starts a buffer if channel state permits. Interrupt service routines update request counters and service counters; `dim_service_channel()` reports completed buffers and readiness. Channel destruction clears hardware tables and frees DBR allocation.

## Dependencies
The file depends on Linux I/O accessors, local register layout from `reg.h`, error codes from `errors.h`, and callback `dimcb_on_error()` provided by `dim2.c`.

## Integration Points
`dim2.c` serializes calls into this HAL with `dim_lock`, maps MOST channel types to `dim_init_control/async/isoc/sync()`, and consumes channel state to move MBOs through pending/started lists. Register constants in `reg.h` encode the hardware contract.

## Risks
The HAL stores global state in a single static `g`, so it appears designed for one DIM2 instance at a time. DBR allocation and counter normalization are hardware-limited and can fail for invalid or oversized buffer configurations. Several state fields are marked volatile and split by interrupt/task context, so callers must preserve locking discipline. Wrong CT RAM programming can corrupt channel routing or DMA descriptors.

## Test and Build Signals
Build signals include clean linkage with `dim2.c` and no missing register/error definitions. Runtime signals include successful `dim_startup()`, MediaLB lock detection, valid normalized buffer sizes, DBR space decreasing/increasing with enqueues and completions, `DIM_NO_ERROR` for valid channel setup, and underflow/overflow errors logged only for real hardware faults.
