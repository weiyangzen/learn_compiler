# Research: sources/linux/drivers/comedi/drivers/addi_apci_3120.c

## Purpose
This driver supports the ADDI-DATA APCI-3120 and APCI-3001 analog input boards. It is one of the more complex Comedi drivers in this subset, combining analog input with optional DMA-backed async acquisition, optional analog output, digital I/O bits, and a timer/counter/watchdog-like channel.

## Important APIs/Data Structures
- `struct apci3120_board`: distinguishes APCI-3120 from APCI-3001, including AI resolution and AO presence.
- `struct apci3120_dmabuf` and `struct apci3120_private`: hold AMCC/add-on BARs, oscillator base, DMA policy, timer/mode/control state, and digital-output bits.
- DMA helpers: `apci3120_addon_write()`, `apci3120_init_dma()`, `apci3120_setup_dma()`, `apci3120_interrupt_dma()`, `apci3120_dma_alloc()`, `apci3120_dma_free()`.
- Timer helpers: `apci3120_ns_to_timer()`, `apci3120_timer_write()`, `apci3120_timer_read()`, `apci3120_timer_set_mode()`, `apci3120_timer_enable()`, `apci3120_exttrig_enable()`.
- AI command path: `apci3120_set_chanlist()`, `apci3120_ai_cmdtest()`, `apci3120_ai_cmd()`, `apci3120_cancel()`, `apci3120_interrupt()`, `apci3120_ai_insn_read()`.
- AO and DIO: `apci3120_ao_insn_write()`, `apci3120_di_insn_bits()`, `apci3120_do_insn_bits()`.
- Timer subdevice: `apci3120_timer_insn_config()`, `apci3120_timer_insn_read()`.

## Control Flow
Attach resolves the board descriptor, allocates private data, enables PCI and bus mastering, records BARs for the AMCC bridge, main register block, and add-on DMA window, resets the board, optionally requests a shared IRQ, and allocates DMA buffers when IRQs are available. It derives the oscillator period from hardware revision bits or board type, then allocates five subdevices: AI, optional AO, DI, DO, and timer.

Synchronous AI reads use `apci3120_ai_insn_read()`: configure a one-channel chanlist, put timer 0 in mode 4, trigger conversions by writing timer divisors, and poll end-of-conversion with `comedi_timeout()`. Async AI commands are more elaborate. `apci3120_ai_cmdtest()` validates trigger combinations and timing. `apci3120_ai_cmd()` configures mode bits, programs the scan chanlist, optionally arms an external trigger, programs timer 1 for scan pacing and timer 0 for per-sample pacing, then either sets up DMA or falls back to EOS interrupts. The IRQ handler distinguishes board status interrupts from AMCC DMA interrupts, drains FIFO data for EOS interrupts, services completed DMA buffers through `apci3120_interrupt_dma()`, updates async events, and calls `comedi_handle_events()`. Cancel disables DMA on both bridge and add-on sides, clears gating/interrupt mode, and resets command state.

The timer subdevice is separate from AI pacing. It reuses timer 2 as a counter/timer/watchdog-style resource exposed through `INSN_CONFIG_*` operations and raw reads.

## Dependencies
- Comedi PCI, async, and timeout helpers.
- AMCC S5933 bridge definitions for DMA and interrupt programming.
- Linux DMA-coherent allocation APIs and IRQ infrastructure.

## Integration Points
This driver is a good example of deep integration with the Comedi async engine: it uses `dev->read_subdev`, async buffers, end-of-scan events, timing helpers, and optional DMA to deliver analog input streams. It also shares the same PCI and readback helper infrastructure used by simpler drivers.

## Risks
- DMA setup is hardware-specific and split across AMCC bridge and add-on windows; mistakes in either side can silently corrupt acquisition.
- The driver has two acquisition paths, DMA and EOS-interrupt FIFO draining, which increases state complexity.
- Timer and mode registers are multiplexed across AI pacing, digital outputs, and timer-2 functionality, so unrelated features can interact if sequencing is wrong.
- Some code comments indicate safety assumptions, such as timer-2 interrupts not being enabled by the driver.

## Test/Build Signals
- Probe success with IRQ allocation should allocate DMA buffers and expose async AI support; without IRQ, AI falls back to instruction reads only.
- `apci3120_ai_cmdtest()` provides a strong functional contract around timing and trigger relationships.
- The presence of both AO readback allocation and DMA-coherent buffers makes this driver a useful build/link stress case for Comedi core helpers.
