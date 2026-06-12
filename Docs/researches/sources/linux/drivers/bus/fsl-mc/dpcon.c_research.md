# Research: sources/linux/drivers/bus/fsl-mc/dpcon.c
## Purpose
This file provides Management Complex command wrappers for DPCON objects, which model data-path concentrators/channels within the DPAA2 fsl-mc environment. It exposes lifecycle control, attribute retrieval, and notification-destination configuration.

## Important APIs/Data Structures
The exported API includes `dpcon_open()`, `dpcon_close()`, `dpcon_enable()`, `dpcon_disable()`, `dpcon_reset()`, `dpcon_get_attributes()`, and `dpcon_set_notification()`. These functions marshal MC commands through `struct fsl_mc_command` and decode results into `struct dpcon_attr` or from `struct dpcon_notification_cfg`.

Important response fields are the object ID, `qbman_ch_id`, and `num_priorities`, which tell callers how the concentrator maps into QBMan resources.

## Control Flow
Like the other small object-API files, each function builds a command header, fills command parameters if needed, invokes `mc_send_command()`, and decodes the response. `dpcon_set_notification()` is the only more specialized path: it programs a target DPIO ID, priority, and opaque `user_ctx` for notification delivery.

## Dependencies
The file depends on the generic MC I/O layer and on command/response layouts from `fsl-mc-private.h`. It uses standard endianness conversion helpers to translate between host fields and the MC firmware ABI.

## Integration Points
The wrappers are part of the core fsl-mc bus aggregate and are typically used by allocator, bus, or function drivers that need to claim/configure DPCON resources discovered under a DPRC container.

## Risks
The implementation is simple, but the notification programming API is sensitive to caller correctness: wrong DPIO IDs or priorities will misroute notification traffic while still looking like a successful command transaction. As with the other wrappers, protocol definition mismatches between driver and firmware are the biggest structural risk.

## Test/Build Signals
Build signals are successful compilation/export of the symbols and inclusion in `mc-bus-driver.o`. Runtime signals come from callers successfully retrieving channel attributes and receiving notifications at the configured DPIO endpoint after `dpcon_set_notification()` executes.
