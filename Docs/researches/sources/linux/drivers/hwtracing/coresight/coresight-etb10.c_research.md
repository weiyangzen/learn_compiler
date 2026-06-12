# Research: sources/linux/drivers/hwtracing/coresight/coresight-etb10.c

## Purpose
This file implements the CoreSight ETB10 Embedded Trace Buffer sink driver. It captures trace into on-chip RAM, exposes data through a misc character device for sysfs-style use, and integrates with perf AUX buffers.

## Important APIs and Data Structures
- ETB register and bit macros define RAM pointers, control, status, trigger, formatter flush/status, and integration registers.
- `struct etb_drvdata` stores MMIO base, optional `atclk`, CoreSight device, misc device, spinlock, reader guard, monitored PID, RAM dump buffer, buffer depth, and trigger counter.
- Sink operations implement enable/disable plus perf buffer allocation, free, and update.
- File operations implement `open`, `read`, and `release` for `/dev/<etb>`.
- Sysfs attributes expose trigger counter and management registers.

## Control Flow
Probe maps the AMBA resource, gets the optional trace clock, reads buffer depth, allocates a CPU-side dump buffer, obtains platform data, registers a CoreSight buffer sink, registers a misc device, and drops runtime PM. Enabling from sysfs refuses active perf use, claims hardware, clears RAM, programs trigger/formatter/control, and sets mode. Enabling from perf additionally binds the sink to the perf owner PID and initializes AUX write position. Disable decrements the CoreSight refcount and, on last user, flushes/stops the formatter, dumps RAM into the CPU buffer, disclaims hardware, clears PID, and disables mode.

## Dependencies
The driver depends on AMBA, CoreSight core/sink APIs, ETM perf buffer helpers, PM runtime, miscdevice/file operations, user copy helpers, circular buffer macros, clocks, and CoreSight timeout/claim helpers.

## Integration Points
The CoreSight core treats ETB as `CORESIGHT_DEV_TYPE_SINK` with buffer sink subtype, so it can be default-selected or explicitly targeted. Perf uses `alloc_buffer`, `set_buffer`, and `update_buffer` to move ETB RAM contents into AUX pages. Userspace can read trace data through the registered misc device after sysfs capture. Management attributes use CoreSight simple register macros.

## Risks
ETB RAM pointers are word-based while perf AUX buffers are byte-based; alignment and unit conversions are error-prone. When RAM wraps or data is truncated, barrier packets and perf truncation flags must be inserted correctly for decoders. Sysfs and perf modes are mutually exclusive, and PID binding prevents unrelated perf sessions from sharing the sink. `etb_read()` adjusts length but depends on callers not reading beyond buffer bounds after EOF-like conditions.

## Test and Build Signals
Build signal is the AMBA ETB10 driver. Runtime validation includes ETB probe, misc device creation, sysfs enable/read producing nonzero trace buffers, perf AUX capture through ETM, correct behavior in snapshot and non-snapshot modes, and timeout-free formatter flush/stop during disable.
