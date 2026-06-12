# Research: sources/linux/drivers/comedi/drivers/mf6x4.c

## Purpose
This file implements the Comedi PCI driver for Humusoft MF634 and MF624 DAQ boards. It provides immediate analog input/output and 8-bit digital input/output while abstracting the fact that the two board variants place equivalent register blocks in different PCI BARs.

## Important APIs/data structures
- `struct mf6x4_board` records the effective BAR mapping order for each supported board.
- `struct mf6x4_private` caches remapped BAR0/BAR2 pointers and a normalized `gpioc_reg` pointer used by both boards.
- `mf6x4_ai_insn_read()` configures one ADC channel, triggers conversion, polls end-of-conversion, and reads a 14-bit sample.
- `mf6x4_ao_insn_write()` enables DAC output through the GPIOC register and writes per-channel DAC values.
- `mf6x4_auto_attach()` remaps the board-specific BARs and instantiates subdevices.

## Control flow
`mf6x4_auto_attach()` selects a board descriptor from the PCI ID table, enables PCI, allocates private state, remaps the three relevant BARs according to the chosen board, computes the correct GPIOC register location, and allocates four subdevices.

Analog input is synchronous: the driver writes a one-channel scan-list entry, triggers conversion by reading `MF6X4_ADSTART_REG`, waits until the GPIOC `EOLC` bit goes low, and then reads a 14-bit sample from `MF6X4_ADDATA_REG`, translating it from two’s complement to Comedi’s offset-binary representation. AO writes first force instantaneous DAC update plus DAC enable through `gpioc_reg`, then write the requested sample to the chosen DAC register. DI and DO use straightforward MMIO reads/writes.

## Dependencies
- Linux PCI MMIO and delay support.
- Comedi PCI helpers and readback allocation.
- Board-specific BAR-layout abstraction defined locally.

## Integration points
- Registered through `module_comedi_pci_driver()`.
- Exposes `AI`, `AO`, `DI`, and `DO` Comedi subdevices.
- Encapsulates board-variant-specific BAR differences behind one driver name and one subdevice layout.

## Risks
- Correct operation depends on the hard-coded BAR-number tables for MF634 vs MF624.
- There is no interrupt or DMA path; acquisition is purely polling-based.
- AO writes modify a shared GPIOC register to force DAC enable/update behavior, so there may be board-global side effects if future features use the same register.
- The AI channel-select macro uses `BIT(chan)` directly, which assumes hardware wants one-hot channel selection rather than a channel number field.

## Test/build signals
- Header status is `works`.
- The file includes variant-specific PCI IDs and explicit BAR remap checks.
- No in-file tests exist; the main validation signals are attach-time resource failures and timeout returns.
