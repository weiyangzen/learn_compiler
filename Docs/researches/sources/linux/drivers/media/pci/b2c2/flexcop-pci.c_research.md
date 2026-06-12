# Research: sources/linux/drivers/media/pci/b2c2/flexcop-pci.c

## Purpose

`flexcop-pci.c` is the PCI bus binding for B2C2 FlexCopII/FlexCopIII digital TV devices. It discovers supported PCI devices, maps device registers, installs the IRQ handler, connects the generic `flexcop_device` callbacks to PCI register access and stream control, allocates DMA buffers, and feeds received transport-stream data into the FlexCop demux path. It also contains an IRQ watchdog that resets hardware PID feeds if streaming appears stalled.

## Important APIs/Data Structures

- Module parameters:
  - `enable_pid_filtering`: controls whether hardware PID filtering is used.
  - `irq_chk_intv`: controls the delayed-work watchdog interval.
  - `debug`: enables categorized debug output when FlexCop debug support is configured.
- `struct flexcop_pci`: the PCI-private state. It tracks the `pci_dev`, init-state flags, mapped MMIO base, two `struct flexcop_dma` buffers, active DMA half, timer/current-position bookkeeping, IRQ lock, delayed work, and the owning `struct flexcop_device`.
- `flexcop_pci_read_ibi_reg()` / `flexcop_pci_write_ibi_reg()`: implement generic FlexCop register callbacks through `readl()` and `writel()` against the mapped PCI BAR.
- `flexcop_pci_stream_control()`: bus-level stream start/stop callback used by the generic FlexCop core.
- `flexcop_pci_probe()` / `flexcop_pci_remove()`: PCI driver lifetime hooks.

## Control Flow

Probe allocates a generic FlexCop device with space for `struct flexcop_pci`, fills callback pointers (`read_ibi_reg`, `write_ibi_reg`, `i2c_request`, `get_mac_addr`, `stream_control`), records PID-filtering and device metadata, then initializes PCI resources. PCI initialization enables the device, sets bus mastering, requests regions, maps BAR 0, records driver data, initializes the IRQ lock, and requests a shared IRQ.

After generic FlexCop initialization, `flexcop_pci_dma_init()` allocates DMA1 and DMA2 coherent buffers using `flexcop_dma_allocate()`. It then routes media/network SRAM destinations to DMA1 and CA output/input destinations to DMA2. Probe also initializes delayed watchdog work and schedules it when `irq_chk_intv > 0`.

Stream start programs both DMA engines, configures DMA1 timer cycle zero, starts both DMA1 sub-address halves, clears `last_dma1_cur_pos`, enables DMA1 timer IRQs, and snapshots the IRQ count. Stream stop disables the timer IRQ and stops both DMA1 sub-addresses.

The ISR reads `irq_20c` under `irq_lock`, logs status errors, and handles either page-change or timer interrupts. On `DMA1_IRQ_Status`, it passes one full half-buffer through `flexcop_pass_dmx_packets()` and flips `active_dma1_addr`. On `DMA1_Timer_Status`, it reads the current DMA address, computes the byte offset relative to DMA1 buffer start, handles wraparound, and passes byte ranges through `flexcop_pass_dmx_data()`. Unexpected interrupts return `IRQ_NONE`.

The watchdog checks whether `fc->feedcount` is nonzero and whether the ISR count changed since the last interval. After repeated stalls it walks `fc->demux.feed_list` under `fc->demux.lock`, disables each PID feed, then reenables each PID feed to reset filtering.

## Dependencies

This file depends on `flexcop-common.h` and the broader FlexCop core for device allocation, initialization, I2C, EEPROM MAC lookup, SRAM destination routing, PID feed control, demux packet/data handoff, and register definitions. It depends on Linux PCI, IRQ, MMIO, spinlock, workqueue, DVB demux, and module infrastructure. The DMA helper functions come from `flexcop-dma.c`.

## Integration Points

The file registers a `pci_driver` named `b2c2_flexcop_pci` for PCI device `13d0:2103`. It is the bridge between PCI resource management and the generic FlexCop DVB stack. Its stream-control callback is invoked by the FlexCop core when feeds begin or end. Its ISR and watchdog integrate with the DVB demux feed list and PID filter state.

## Risks

- Timer IRQ handling computes offsets from hardware DMA current address; out-of-range offsets jump to the common unlock path without feeding data, so bad hardware state can silently drop data except for debug output.
- The watchdog modifies PID feeds while holding the demux lock; feed-control implementations must be safe in that context.
- DMA1 size must remain a multiple of 188-byte TS packets for page-mode packet handoff; the default buffer uses `1280 * 188`.
- Init-state flags protect teardown, but any future changes must preserve unwind ordering: IRQ/resource setup, generic device init, DMA init, delayed work scheduling.

## Test/Build Signals

Build signals include successful compilation of the PCI FlexCop module and resolution of FlexCop core callbacks and DMA helper exports. Runtime signals include probe messages with card revision, successful BAR mapping and shared IRQ registration, DMA allocation success, visible IRQ count progress under debug, no watchdog PID reset loop during steady streaming, and clean `remove()` cancellation of delayed work before freeing DMA and device resources.
