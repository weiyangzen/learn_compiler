# Research: sources/linux/drivers/scsi/sym53c8xx_2/sym_fw.c

## Purpose
`sym_fw.c` builds, selects, patches, and relocates SCRIPTS firmware templates for the Symbios/LSI 53C8XX driver. It instantiates firmware descriptors, fills generated data-move sections, computes bus-address lookup tables, applies chip-specific script patches, chooses firmware based on chip features, and binds relocatable script words to runtime physical/MMIO addresses.

## Important APIs/Data Structures
The main exported APIs are `sym_find_firmware(struct sym_chip *chip)` and `sym_fw_bind_script(struct sym_hcb *np, u32 *start, int len)`. Firmware instances are `struct sym_fw` descriptors created with `SYM_FW_ENTRY`. Offset tables (`struct sym_fwa_ofs`, `sym_fwb_ofs`, `sym_fwz_ofs`) are generated from script template structure offsets. Runtime patch functions are `sym_fw1_patch`, `sym_fw2_patch`, and setup functions `sym_fw1_setup`, `sym_fw2_setup`.

## Control Flow
At compile time, the file includes firmware template headers with renamed symbols to instantiate firmware #1 and firmware #2 script arrays and offset tables. At setup time, firmware setup fills `data_in` and `data_out` script areas with table-move instructions and computes label bus-address tables from runtime script base addresses. Patch routines modify copied script templates for LED support, immediate arbitration policy, queue/targ table addresses, DAC availability, C1010-specific behavior, and phase-mismatch data addresses.

`sym_find_firmware` selects firmware #2 for chips with `FE_LDSTR`, falls back to firmware #1 for generic chips lacking incompatible features when generic support is enabled, or returns `NULL`. `sym_fw_bind_script` walks the script words, converts opcodes to script-endian, removes unsupported no-flush or wide CHMOV features when needed, determines how many following words need relocation, resolves relocation tags against MMIO, script A/B bases, or controller softc base, and panics on unknown relocations.

## Dependencies
The file depends on `sym_glue.h` for driver state, `sym_fw.h` relocation/descriptors, `sym_defs.h` opcode/register macros, firmware template headers, PCI device IDs, chip feature bits, endian conversion helpers, and runtime objects such as `struct sym_hcb`, `struct sym_data`, `struct sym_dsb`, and queue bus addresses.

## Integration Points
Host attach code selects a `struct sym_fw`, copies its script templates into DMA-visible script memory, runs `setup` and `patch`, and calls `sym_fw_bind_script` before starting the SCRIPTS processor. The computed `np->fwa_bas`, `np->fwb_bas`, and `np->fwz_bas` tables are used by C code and scripts for jumps, interrupts, and data movement.

## Risks
Script binding is brittle: opcode classification determines argument count and relocation behavior, so new script instructions must be reflected here. A zero opcode is treated as an error unless represented by `SCR_DATA_ZERO`. Incorrect chip feature flags can leave unsupported instructions in firmware or remove required workarounds. Relocation tags share high bits with raw addresses; untagged nonzero addresses panic. DAC and C1010 patches depend on precise hardware revision checks.

## Test/Build Signals
Build signals include successful compilation with generic firmware enabled/disabled and 32-bit versus 64-bit DMA addressing modes. Runtime signals include non-NULL firmware selection for supported chips, successful setup/patch/bind without script errors or relocation panics, correct queue bus addresses in script B, and operational SCSI I/O on both generic and load/store-capable controllers.
