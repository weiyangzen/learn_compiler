# Research: sources/linux/drivers/comedi/drivers/amplc_pci230.c

## Purpose

This driver supports Amplicon PCI230, PCI230+, PCI260, and PCI260+ multifunction boards. It exposes analog input on all models, analog output on PCI230 variants, and 8255 digital I/O on boards that physically include the DIO block, while also supporting fairly rich Comedi command/interrupt-driven acquisition and generation modes.

## Important APIs/Data Structures

- `struct pci230_board` captures the static model contract: board name, PCI ID, AI/AO resolution, minimum hardware version for `+` boards, and whether the board has DIO.
- `struct pci230_private` carries register shadows, detected hardware version, ownership of shared counter/timer resources, interrupt-enable state, and separate locking for ISR, AI stop, AO stop, and shared-resource arbitration.
- The helper pair `pci230_claim_shared()` / `pci230_release_shared()` arbitrates use of counters CT0/CT1/CT2 between AI and AO command engines.
- AI instruction and command entry points are `pci230_ai_insn_read()`, `pci230_ai_cmdtest()`, `pci230_ai_cmd()`, and `pci230_ai_cancel()`.
- AO instruction and command entry points are `pci230_ao_insn_write()`, `pci230_ao_cmdtest()`, `pci230_ao_cmd()`, and `pci230_ao_cancel()`.
- Interrupt-time execution is handled by `pci230_interrupt()`, which dispatches to `pci230_handle_ai()`, `pci230_handle_ao_fifo()`, or `pci230_handle_ao_nofifo()`.
- Timing helpers such as `pci230_ns_to_single_timer()`, `pci230_ct_setup_ns_mode()`, and `pci230_cancel_ct()` abstract the board’s 8254-based pacing network.

## Control Flow

- `pci230_auto_attach()` identifies the exact board variant, enables PCI resources, reads the `+` hardware version and extended-function state, initializes ADC/DAC defaults, optionally requests an IRQ, allocates the 8254 pacer, and creates up to three subdevices: AI, AO, and DIO.
- Instruction-mode AI in `pci230_ai_insn_read()` configures single-ended or differential gain/channel selection, forces conversions through CT2 to avoid software-trigger issues on some hardware, toggles CT2 for each sample, waits with `comedi_timeout()`, and post-processes bipolar data in `pci230_ai_read()`.
- Instruction-mode AO in `pci230_ao_insn_write()` selects the output range, writes either DAC output register directly, and updates the subdevice readback buffer.
- `pci230_ai_cmdtest()` and `pci230_ao_cmdtest()` enforce complex trigger legality, timer minima/maxima, hardware-version-specific features, and channel-list restrictions. The AI validator also encodes hardware quirks such as the buggy multi-channel subsequence requirement on some `+` boards.
- `pci230_ai_cmd()` claims shared counters, programs scan-list and gain masks, resets the ADC FIFO twice with a deliberate settling delay, configures CT0/CT1/CT2 as needed for scan and conversion timing, and then either starts immediately or installs an internal trigger callback.
- `pci230_ai_start()` finalizes conversion trigger selection, updates FIFO interrupt thresholds, enables timer gates or internal trigger hooks, and enables ADC interrupts.
- `pci230_handle_ai()` drains the ADC FIFO based on status bits or programmable FIFO levels, writes samples into the Comedi async buffer, detects FIFO overflow, and adjusts future interrupt thresholds.
- `pci230_ao_cmd()` optionally claims CT1 for timed scans, programs per-channel output enable/range state, enables DAC FIFO mode on hardware version 2+, sets up pacing, and arms an internal trigger start callback.
- `pci230_ao_start()` preloads the DAC FIFO when available, selects timer/external/software scan triggering, enables the relevant interrupt source, and ungates the timer when needed.
- `pci230_interrupt()` disables active interrupt sources, runs the relevant AI/AO service routines, re-enables whatever sources remain armed, and then pushes events back into Comedi.

## Dependencies

- Comedi PCI core plus 8254 and 8255 support from `<linux/comedi/comedi_pci.h>`, `<linux/comedi/comedi_8254.h>`, and `<linux/comedi/comedi_8255.h>`.
- Kernel interrupt, delay, and module APIs.
- Board-local register semantics and clock/gate routing tables defined in this file.

## Integration Points

- AI integrates with Comedi as a `COMEDI_SUBD_AI` subdevice with both instruction and async command paths when an IRQ is available.
- AO integrates as a `COMEDI_SUBD_AO` subdevice on PCI230 models; hardware version determines whether streaming uses direct register writes or the DAC FIFO.
- DIO integrates through `subdev_8255_io_init()` on boards with the PPI block.
- Counter/timer routing is shared between AI and AO, so the driver’s resource-ownership layer is a critical integration point between otherwise independent subdevices.
- External triggering integrates either through DIO channel 16 on PCI230-class boards or dedicated EXTTRIG/EXTCONVCLK pins on `+` models, depending on feature set.

## Risks

- The file contains several documented hardware-specific quirks: differential-channel semantics differ between original and `+` boards, some `+` revisions require channel 0 in multi-channel subsequences, and external-trigger support depends on exact hardware generation.
- AI and AO share timer resources, so concurrent commands can legitimately fail with `-EBUSY`; weakening that arbitration would create cross-subdevice corruption.
- Stop paths are concurrency-heavy and rely on separate locks plus CPU tracking to avoid tearing down hardware state while the ISR is still executing.
- FIFO underrun, FIFO overrun, or missing host-buffer data can all propagate as Comedi error/overflow events; the interrupt path must remain precise to avoid silent sample loss.

## Test/Build Signals

- Build signal: the module must register successfully through `module_comedi_pci_driver(amplc_pci230_driver, amplc_pci230_pci_driver)` and compile with Comedi 8254/8255 support.
- Attach signal: probe should log the PCI device, detect the correct model, and, on `+` boards, read a hardware version that satisfies the board descriptor.
- Behavioral signal: AI instruction reads should work in single-ended and differential modes; AI command mode should exercise timer, follow, external, and internal triggering combinations allowed by `pci230_ai_cmdtest()`.
- Behavioral signal: AO command mode should differ by hardware version, with FIFO-driven interrupts on hardware version 2+ and CT1-driven scan interrupts on older boards.
- Failure signal: kernel messages such as `AI FIFO overrun`, `AO FIFO underrun`, `AO buffer underrun`, or `bad hardware version` pinpoint the most fragile runtime paths.
