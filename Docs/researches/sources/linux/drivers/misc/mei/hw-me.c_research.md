# Research: sources/linux/drivers/misc/mei/hw-me.c

## Purpose
`hw-me.c` implements the hardware backend for standard Intel MEI/ME devices. It adapts MEI core operations to ME MMIO registers, circular buffers, interrupts or polling, firmware status registers, reset/start sequencing, runtime power management, and per-platform configuration.

## Important APIs/Data Structures
The core output is `mei_me_hw_ops`, a `struct mei_hw_ops` table supplying firmware/TRC status, host/HW readiness, reset/config/start, PG state and transitions, interrupt control, buffer accounting, write, read-header, and read-slot callbacks. Exported functions include `mei_me_irq_quick_handler()`, `mei_me_irq_thread_handler()`, `mei_me_polling_thread()`, `mei_me_get_cfg()`, `mei_me_dev_init()`, `mei_me_pg_enter_sync()`, and `mei_me_pg_exit_sync()`. The file also defines many `struct mei_cfg` instances for platform families and quirks.

## Control Flow
Startup config reads H_CSR to derive host-buffer depth and reads firmware status to detect D0i3. Reset asserts `H_RST`, clears/sets host ready bits, optionally exits low power, and waits for firmware readiness. Start waits for hardware-ready notification, releases reset, checks GSC PXP state, and sets host ready. The threaded IRQ clears interrupt status, handles firmware reset requests, processes PG/D0i3 events, wakes reset/start waiters, reads messages through `mei_irq_read_handler()`, writes queued messages through `mei_irq_write_handler()`, completes callbacks, and re-enables interrupts. Polling mode runs the same thread handler when no IRQ is assigned.

## Dependencies
The file depends on `mei_dev.h`, `hbm.h`, `hw-me.h`, `hw-me-regs.h`, and `mei-trace.h`. It integrates with the shared interrupt code, HBM power-gating messages, runtime PM, PCI config-space access through a backend `read_fws` callback, kthreads, and kernel IRQ APIs.

## Integration Points
PCI/platform probe code uses `mei_me_get_cfg()` and `mei_me_dev_init()` to allocate a `struct mei_device` with ME-specific private data. `init.c` consumes the registered `mei_hw_ops`. `main.c` sysfs paths call the firmware/TRC status hooks. Runtime PM code can use `mei_me_pg_enter_sync()` and `mei_me_pg_exit_sync()`.

## Risks
Reset and interrupt ordering is sensitive: stale `H_RST`, missing `H_RDY`, D0i3 completion, or firmware-not-ready interrupts can schedule resets. Buffer slot calculations rely on hardware read/write pointers and return overflow errors if inconsistent. Polling mode must avoid IRQ synchronization assumptions. Platform configuration and firmware SKU quirks must match PCI IDs or the wrong feature set may be enabled.

## Test/Build Signals
Build signals include successful export of ME backend symbols and no missing register constants. Runtime signals include successful `mei_start()`, stable IRQ or polling operation, correct fw_status/trc sysfs reads, no repeated reset-work loops, and successful runtime suspend/resume or PG transitions.
