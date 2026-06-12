# Research: sources/linux/drivers/comedi/drivers/amplc_pci224.c

## Purpose

This driver supports Amplicon PCI224 and PCI234 PCI analog-output boards inside Comedi. It exposes one AO subdevice for immediate writes and for buffered command-driven waveform output, including timer-driven or externally triggered scan pacing.

## Important APIs/Data Structures

- `struct pci224_board` describes per-model capabilities: board name, AO channel count, sample width, Comedi range table, hardware range encoding, and range-compatibility checks.
- `struct pci224_private` stores BAR addresses, AO command state, spinlock-protected interrupt state, FIFO/DAC configuration, enabled-channel bitmap, and temporary scan-order buffers.
- `pci224_ao_set_data()` is the direct-write helper used by `pci224_ao_insn_write()`; it programs channel enable, DAC range, FIFO data, and software trigger for one conversion.
- Command entry points are `pci224_ao_cmdtest()`, `pci224_ao_cmd()`, `pci224_ao_cancel()`, and `pci224_ao_munge()`.
- Runtime command handling is split across `pci224_ao_start()`, `pci224_ao_handle_fifo()`, `pci224_ao_stop()`, and `pci224_interrupt()`.
- PCI integration is provided by `pci224_auto_attach()`, `pci224_detach()`, `amplc_pci224_pci_probe()`, and `module_comedi_pci_driver(...)`.

## Control Flow

- Module probing matches PCI device IDs `0x0007` and `0x0008`, then `pci224_auto_attach()` selects the correct `pci224_board`, enables PCI resources, allocates AO scan buffers, initializes the DAC/FIFO state, allocates an 8254 pacer, allocates one AO subdevice, and optionally registers a shared IRQ.
- Instruction writes flow through `pci224_ao_insn_write()`, which repeatedly calls `pci224_ao_set_data()` and updates Comedi readback state.
- Command validation in `pci224_ao_cmdtest()` checks allowed trigger combinations, timer bounds, exclusive use of the single external trigger line, and channel-list rules such as no duplicates and compatible ranges.
- `pci224_ao_cmd()` translates the channel list into a hardware enable mask and load order, resets/configures the FIFO, optionally arms the 8254 pacer, and either installs an internal trigger callback or enables external-start interrupts.
- Once started, `pci224_interrupt()` disables active interrupt sources, distinguishes external-trigger and DAC FIFO events, starts or stops the command if the external line is used for start/stop, and delegates FIFO refills to `pci224_ao_handle_fifo()`.
- `pci224_ao_handle_fifo()` estimates FIFO room from `DACCON`, pulls scans from the Comedi buffer, writes samples in rank order, changes interrupt thresholds near end-of-acquisition, and only switches the hardware scan trigger away from `TRIG_NONE` after the FIFO is primed.
- `pci224_ao_stop()` shuts down interrupts, waits for a concurrently running ISR when necessary, resets the DAC back to instruction-write mode, and clears the started bit.

## Dependencies

- Core Comedi PCI support from `<linux/comedi/comedi_pci.h>`.
- 8254 counter/timer helpers from `<linux/comedi/comedi_8254.h>` for scan pacing.
- Kernel IRQ, slab, and module facilities.
- PCI BAR2/BAR3 register programming defined in this file.

## Integration Points

- Comedi sees one `COMEDI_SUBD_AO` subdevice with `insn_write`, `do_cmd`, `do_cmdtest`, `cancel`, and `munge` hooks.
- Timer-driven scans depend on the Comedi 8254 pacer object attached to the board’s Z2 counters.
- User-space streaming depends on Comedi async buffer helpers such as `comedi_buf_read_samples()`, `comedi_nscans_left()`, and `comedi_handle_events()`.
- The interrupt path integrates external trigger events and FIFO refill events through the board interrupt mask register.

## Risks

- The file documents a hardware caveat where the first scan may trigger falsely when changing from trigger-none to timer or external triggering; that behavior is intentionally worked around only partially.
- All PCI224 channels share one range setting, so one channel’s write or command can silently affect voltage interpretation on other channels.
- Shutdown is concurrency-sensitive: `pci224_ao_stop()` and `pci224_interrupt()` coordinate through `ao_spinlock`, CPU tracking, and `intr_running`, so regressions here could deadlock or race hardware reconfiguration.
- FIFO underrun and host-buffer underrun are both possible in command mode; the driver reports them through Comedi async events but cannot recover transparently.

## Test/Build Signals

- Build signal: the file must compile as a Comedi PCI driver and bind through `module_comedi_pci_driver(amplc_pci224_driver, amplc_pci224_pci_driver)`.
- Attach signal: successful probe logs the PCI device and board name, allocates an AO subdevice, and optionally acquires an IRQ.
- Behavioral signal: `ao_insn_write` should update readback immediately, while command mode should honor `TRIG_INT` or `TRIG_EXT` start, `TRIG_TIMER` or `TRIG_EXT` scan pacing, and counted or continuous stop modes.
- Failure signal: kernel logs such as `AO buffer underrun` or IRQ allocation failures indicate the critical runtime paths are being exercised.
