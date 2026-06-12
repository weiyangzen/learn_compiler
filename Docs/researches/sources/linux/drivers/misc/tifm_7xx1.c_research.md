# Research: sources/linux/drivers/misc/tifm_7xx1.c

## Purpose
`tifm_7xx1.c` is the PCI host driver for TI FlashMedia controllers. It detects inserted flash media sockets, powers sockets, handles host interrupts, and registers per-socket `tifm_dev` devices with the TIFM core.

## Important APIs/Data Structures
The driver uses `struct tifm_adapter` and `struct tifm_dev` from the TIFM core. Important callbacks are the PCI `probe`/`remove`, `tifm_7xx1_isr()`, `tifm_7xx1_switch_media()` work function, socket power helpers, suspend/resume hooks, and adapter callbacks `eject` and `has_ms_pif`.

## Control Flow
Probe enables the PCI device, requests regions, enables INTx, allocates a TIFM adapter with two or four sockets based on PCI id, maps BAR0, requests the shared IRQ, registers the adapter, and enables socket-change interrupts. The ISR disables global interrupt delivery, calls socket data/card event handlers, records socket-change bits, and either completes resume handling, re-enables interrupts, or queues media-switch work. The media switcher unregisters removed devices, powers sockets off/on to detect media type, allocates/registers new `tifm_dev` children, and reenables per-socket interrupts. Remove disables callbacks/interrupts, removes the adapter and child devices, powers sockets off, unmaps resources, and disables PCI.

## Dependencies
The file depends on PCI, DMA mapping, MMIO register definitions from `<linux/tifm.h>`, TIFM core exports such as `tifm_alloc_adapter()`, `tifm_add_adapter()`, `tifm_queue_work()`, and child device registration with the Linux device model.

## Integration Points
This is the hardware-facing producer for the TIFM bus implemented in `tifm_core.c`. It sets adapter callbacks used by child card drivers through `tifm_eject()` and `tifm_has_ms_pif()`. Socket events are delegated to the currently bound `tifm_dev` driver's `card_event` and `data_event` callbacks.

## Risks
Power toggling uses sleeps and polling loops with fixed bounds, so marginal hardware timing may affect detection. ISR and media-switch work coordinate through `fm->lock` and `socket_change_set`; missed or stale bits could leave interrupts disabled or devices not updated. Resume uses a stack completion and `finish_me`, requiring strict clearing before normal operation resumes. Remove swaps callbacks to dummy handlers before teardown to avoid late child calls.

## Test/Build Signals
Build requires PCI, TIFM core, and the relevant TI PCI ids. Runtime signals include adapter device creation, IRQ handling without `IRQ_NONE` storms, correct socket add/remove messages, child device registration for xD/MS/SD media, suspend/resume preserving matching sockets, and clean removal with sockets powered down.
