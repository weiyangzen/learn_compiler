# Research: sources/linux/drivers/media/pci/cx88/cx88-mpeg.c

## Purpose
`cx88-mpeg.c` is the PCI function #2 manager for cx2388x MPEG transport stream capture. It owns TS DMA setup, MPEG IRQ handling, power management for function 2, and registration of mini-drivers such as `cx88-dvb` and `cx88-blackbird`.

## Important APIs/Data Structures
- Exported DMA helpers: `cx8802_start_dma()`, `cx8802_buf_prepare()`, `cx8802_buf_queue()`, and `cx8802_cancel_buffers()`.
- Exported manager APIs: `cx8802_register_driver()`, `cx8802_unregister_driver()`, and `cx8802_get_driver()`.
- `struct cx8802_dev` holds PCI state, MPEG queue, vb2 MPEG queue, packet sizing, attached mini-driver list, and function-specific state.
- `struct cx8802_driver` is the mini-driver contract with `probe`, `remove`, `advise_acquire`, `advise_release`, and request callbacks.

## Control Flow
PCI probe obtains the shared `cx88_core`, rejects boards without MPEG support, allocates `cx8802_dev`, initializes PCI/DMA/IRQ state, adds the device to the global function-2 list, and asynchronously requests DVB or Blackbird modules based on `core->board.mpeg`. Mini-drivers register through `cx8802_register_driver()`, which snapshots their callbacks per device and calls their probe under `core->lock`. DMA preparation builds RISC programs for TS packets, queueing chains buffers with RISC jumps, and `cx8802_start_dma()` programs SRAM channel 28 plus TS registers differently for DVB versus Blackbird. IRQ handling acknowledges PCI and TS status, wakes the vb2 queue on RISC1, dumps SRAM on opcode errors, and stops DMA on broader TS errors. Remove flushes module-request work, removes still-attached mini-drivers, tears down IRQ/DMA, and drops the core reference.

## Dependencies
The file depends on cx88 core register macros, SRAM/RISC helpers, vb2 DMA-sg, PCI IRQ/DMA APIs, workqueues, and board metadata from `cx88.h`. It relies on separate mini-driver modules for actual DVB frontend or hardware MPEG encoder user-visible behavior.

## Integration Points
`core->dvbdev` is populated so analog video code can check MPEG queue busy state. Mini-drivers call `request_acquire()`/`request_release()` to arbitrate shared hardware, with DVB acquisition temporarily switching `core->input` to the DVB input and release restoring `last_analog_input`. IRQ handling delegates shared status bits to `cx88_core_irq()`. `module_pci_driver()` binds device ID `14f1:8802`.

## Risks
The function multiplexes DVB and Blackbird access through `core->active_type_id` and `active_ref`; missing lock discipline can break arbitration. Board-specific TS register programming is fragile and under-commented, with explicit FIXME notes. Error paths stop DMA but do not always cancel buffers unless higher-level code calls cancellation. Asynchronous module loading requires remove-time flushes to avoid use-after-free. Power management has FIXME reinitialization notes and depends on restart queues after reset.

## Test/Build Signals
Build signals include the cx88 MPEG module and mini-drivers linking against exported symbols. Runtime signals include PCI probe logs for `cx2388x 8802 Driver Manager`, successful autoload of `cx88-dvb` or `cx88-blackbird`, TS streaming without `mpeg risc op code error`, and correct suspend/resume streaming recovery. Hardware tests should cover DVB TS capture, Blackbird MPEG capture where present, mini-driver load/unload, and concurrent analog/MPEG access rejection.
