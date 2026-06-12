# Research: sources/linux/drivers/comedi/drivers/addi_apci_16xx.c

## Purpose
This file drives the ADDI-DATA APCI-1648 and APCI-1696 TTL I/O boards. It presents the boards as one or more 32-channel DIO subdevices, depending on total channel count.

## Important APIs/Data Structures
- `struct apci16xx_boardinfo`: maps board name to total TTL channel count.
- Register macros `APCI16XX_IN_REG`, `APCI16XX_OUT_REG`, `APCI16XX_DIR_REG`.
- `apci16xx_insn_config()`: groups channels into 8-bit direction blocks and updates the direction register via `comedi_dio_insn_config()`.
- `apci16xx_dio_insn_bits()`: writes outputs and reads current inputs.
- `apci16xx_auto_attach()`: computes the number of required subdevices and initializes each one.

## Control Flow
The attach path resolves the board descriptor from PCI `driver_data`, enables PCI resources, and uses BAR0 as the register base. It computes how many 32-channel subdevices are required to cover the board’s total TTL lines, allocates them, then initializes each as a `COMEDI_SUBD_DIO` device. All channels start as inputs, and the code writes that default direction to hardware immediately.

At runtime, `apci16xx_insn_config()` interprets the requested channel number as belonging to one of four 8-bit direction groups within the 32-bit subdevice, updates `s->io_bits` through the generic Comedi helper, then writes the full direction mask to the per-subdevice direction register. `apci16xx_dio_insn_bits()` applies output-state changes and always returns the current input register contents.

## Dependencies
- Comedi PCI helper APIs.
- Generic DIO helpers `comedi_dio_insn_config()` and `comedi_dio_update_state()`.

## Integration Points
This driver is a clean example of using the generic Comedi DIO helper layer for grouped direction changes while keeping register addressing board-specific. It relies entirely on the common PCI wrapper for probe/remove.

## Risks
- The subdevice channel-count calculation uses a final partial subdevice only if needed; any off-by-one in board metadata would distort layout.
- Direction control is grouped in 8-bit blocks, so per-channel direction changes are not truly independent.
- The logic assumes 32-channel windows regardless of whether the final board slice is partial.

## Test/Build Signals
- A 48-channel board should create two subdevices; a 96-channel board should create three.
- Reading and writing should exercise both input and output register macros for each subdevice index.
- Because teardown is generic `comedi_pci_detach()`, probe success is the main hardware-specific validation path.
