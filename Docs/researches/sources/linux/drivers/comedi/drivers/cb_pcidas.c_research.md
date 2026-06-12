# Research: sources/linux/drivers/comedi/drivers/cb_pcidas.c

## Purpose

This driver supports a family of Measurement Computing PCI-DAS boards built around the AMCC S5933 PCI controller. It covers analog input, optional analog output, 8255 digital I/O, EEPROM access, and several calibration devices, with both instruction and interrupt-driven command support for AI and, on some boards, AO.

## Important APIs/Data Structures

- `struct cb_pcidas_board` defines each model’s conversion speed, FIFO depth, data width, range-table variant, AO presence, AO FIFO support, calibration-device types, and whether the board uses 1602-style triggering.
- `struct cb_pcidas_private` stores BAR addresses, AMCC interrupt state, AO/AI control shadows, calibration-source selection, and staging buffers used for FIFO transfers.
- AI instruction and command entry points are `cb_pcidas_ai_insn_read()`, `cb_pcidas_ai_insn_config()`, `cb_pcidas_ai_cmdtest()`, `cb_pcidas_ai_cmd()`, and `cb_pcidas_ai_cancel()`.
- AO instruction and command entry points are split between `cb_pcidas_ao_nofifo_insn_write()`, `cb_pcidas_ao_fifo_insn_write()`, `cb_pcidas_ao_cmdtest()`, `cb_pcidas_ao_cmd()`, `cb_pcidas_ao_inttrig()`, and `cb_pcidas_ao_cancel()`.
- Calibration and non-DAQ subdevices are implemented by `cb_pcidas_eeprom_insn_read()`, `cb_pcidas_caldac_insn_write()`, `cb_pcidas_trimpot_insn_write()`, and `cb_pcidas_dac08_insn_write()`, all built around `cb_pcidas_calib_write()`.
- Interrupt-time work is split between `cb_pcidas_ai_interrupt()`, `cb_pcidas_ao_interrupt()`, and the top-level `cb_pcidas_interrupt()`.

## Control Flow

- `cb_pcidas_auto_attach()` selects the model from PCI ID data, enables PCI resources, maps AMCC and board BARs, requests a shared IRQ, allocates separate 8254 pacers for AI and AO, and creates seven subdevices: AI, optional AO, 8255 DIO, EEPROM memory, caldac, trimpot, and optional DAC08 calibration.
- AI instruction reads in `cb_pcidas_ai_insn_read()` optionally enable the calibration input source, configure mux/gain/polarity/reference bits, clear the AI FIFO, trigger conversions by writing the AI data register, poll `cb_pcidas_ai_eoc()`, and read samples from the FIFO/data register.
- `cb_pcidas_ai_insn_config()` lets userspace choose one of eight calibration input sources that subsequent AI reads or calibration writes will use.
- `cb_pcidas_ai_cmdtest()` validates trigger compatibility, board speed limits, channel-list consecutiveness, and timer arguments for interrupt-driven acquisition.
- `cb_pcidas_ai_cmd()` disables calibration mode, clears the trigger state and FIFO, programs mux limits, gain, polarity, and pacer source, loads the AI pacer if timers are used, enables the relevant interrupt mode, and finally selects either software or external start triggering plus optional burst mode.
- AO instruction writes diverge by hardware family: non-1602 boards program direct DAC registers, while 1602-family boards clear and feed the DAC FIFO even for instruction writes.
- `cb_pcidas_ao_cmdtest()` and `cb_pcidas_ao_cmd()` validate and arm streaming AO only on boards with AO FIFO support. The command path sets enabled channels and ranges, clears the DAC FIFO, loads AO pacing counters when needed, selects timer or external scan pacing, and waits for an internal trigger to actually start output.
- `cb_pcidas_ao_inttrig()` preloads the DAC FIFO, enables half-full and empty interrupts, and starts the DAC engine.
- The top-level IRQ handler first acknowledges the AMCC mailbox interrupt source, then reads board status and dispatches AI and AO service routines, which move data between hardware FIFOs and Comedi buffers and raise Comedi async events on completion or error.
- Detach disables AMCC interrupts and releases Comedi PCI resources.

## Dependencies

- Comedi PCI support plus 8254 and 8255 helpers from `<linux/comedi/comedi_pci.h>`, `<linux/comedi/comedi_8254.h>`, and `<linux/comedi/comedi_8255.h>`.
- The AMCC S5933 register definitions in `"amcc_s5933.h"`.
- Kernel delay, interrupt, and module support.
- Board-specific FIFO sizes, trigger semantics, and calibration-device wiring encoded in this file.

## Integration Points

- The driver integrates with Comedi through a broad subdevice set, not just DAQ channels: runtime calibration and EEPROM access are first-class internal subdevices.
- The AMCC S5933 is a critical bridge integration point because board interrupts are surfaced through mailbox interrupt status rather than only native DAQ status bits.
- AI and AO timing each depend on separate 8254 pacer objects, allowing both engines to use counter-based timing without sharing one pacer object.
- The 8255 digital I/O subdevice is delegated to `subdev_8255_io_init()`, while calibration flows integrate AI routing, register serial protocols, and cached readback state.

## Risks

- The file mixes many board variants and feature combinations, so model-specific conditionals are dense; a change for one board family can easily regress another.
- Interrupt-driven AI and AO both depend on careful FIFO servicing. Missed half-full/not-empty interrupts or incorrect stop accounting can produce underrun, overflow, or silent truncation.
- Calibration paths directly manipulate serial control bits for multiple device types; incorrect source selection or bitstream length could corrupt stored analog trim state.
- The interrupt path crosses AMCC acknowledgement and board-local acknowledgement, so getting the order wrong could cause interrupt storms or lost board interrupts.

## Test/Build Signals

- Build signal: the file should compile as a Comedi PCI driver and register through `module_comedi_pci_driver(cb_pcidas_driver, cb_pcidas_pci_driver)`.
- Attach signal: successful probe should allocate seven subdevices, request an IRQ, initialize both pacers, and preload calibration readback values.
- Behavioral signal: AI command mode should honor the constrained trigger matrix and consecutive-channel requirement; AO command mode should only appear on FIFO-capable boards and should start only after internal trigger delivery.
- Behavioral signal: EEPROM reads, caldac writes, trimpot writes, and optional DAC08 writes provide direct exercise of the non-DAQ subdevices.
- Failure signal: kernel messages such as `fifo overflow`, `dac fifo underflow`, or `bug! encountered end of acquisition interrupt?` identify the most fragile runtime paths.
