# Research: sources/linux/drivers/misc/cs5535-mfgpt.c

## Purpose
This file implements the AMD/Geode CS5535/CS5536 Multi-Function General Purpose Timer platform driver and exports allocation, I/O, IRQ, NMI, and reset-event helpers for other kernel users.

## Important APIs/data structures
Exported APIs include `cs5535_mfgpt_toggle_event()`, `cs5535_mfgpt_set_irq()`, `cs5535_mfgpt_alloc_timer()`, `cs5535_mfgpt_free_timer()`, `cs5535_mfgpt_read()`, and `cs5535_mfgpt_write()`. The main data structures are `struct cs5535_mfgpt_timer` and the singleton `cs5535_mfgpt_chip`, which tracks available timers in a bitmap, I/O base, platform device, lock, and initialized flag.

The `mfgptfix` module parameter controls whether initialization resets timers through an undocumented MSR bit or a software unconfiguration pass.

## Control flow
Platform probe validates the reset mode, requests the I/O resource, initializes the singleton chip, scans timers, and marks the chip initialized. `scan_timers()` optionally resets hardware, then reads each timer setup register and marks unused timers available.

Allocation takes a requested timer or finds the first available timer in the requested domain, clears its availability bit, and returns a heap object. Freeing only returns the timer to the bitmap if its setup register shows it was never configured. IRQ setup checks shared paired IRQ routing, rejects disabled/reserved/LPC-routed IRQs, toggles the MFGPT IRQ event, and writes the selected route.

## Dependencies
The file depends on platform-device APIs, spinlocks, I/O port access, x86 MSR access, `linux/cs5535.h`, and CS5535 MFGPT/PIC MSR constants. It registers as platform driver `cs5535-mfgpt`.

## Integration points
Other drivers allocate timers and use exported read/write and event/IRQ helpers. Platform firmware or board code must provide the `cs5535-mfgpt` platform device and I/O resource. The module alias allows platform matching by name.

## Risks
The reset modes are explicitly broad and can disturb firmware-owned timers. IRQ routing is shared between timer pairs, so forced IRQ use can collide with firmware or another Linux user. `soft_reset()` constructs a temporary timer without setting `chip`, yet `cs5535_mfgpt_toggle_event()` only uses `timer->nr`; this is intentional for MSR-only event clearing but easy to misread.

## Test/build signals
Build signals include exported GPL symbols and `MODULE_ALIAS("platform:cs5535-mfgpt")`. Runtime signals include successful resource reservation, logs reporting available timer count, successful allocation/free cycles, and IRQ route setup that avoids IRQ 2 and LPC-routed lines.
