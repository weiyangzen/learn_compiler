# Research: sources/linux/drivers/scsi/sym53c8xx_2/sym_fw.h

## Purpose
`sym_fw.h` defines the firmware descriptor interface for Symbios SCRIPTS code. It standardizes the labels exported by script A/B/Z templates, creates offset and bus-address structures, declares the generic `struct sym_fw`, and provides relocation marker macros used inside firmware template arrays.

## Important APIs/Data Structures
Label generator macros `SYM_GEN_FW_A`, `SYM_GEN_FW_B`, and `SYM_GEN_FW_Z` enumerate script labels that C code can address. `struct sym_fwa_ofs`, `struct sym_fwb_ofs`, and `struct sym_fwz_ofs` hold compile-time offsets; `struct sym_fwa_ba`, `struct sym_fwb_ba`, and `struct sym_fwz_ba` hold runtime bus addresses. `struct sym_fw` describes one firmware: name, script A/B/Z template pointers and sizes, offset tables, and setup/patch callbacks.

`SYM_FW_ENTRY` creates a descriptor from a firmware symbol prefix. `SCRIPTA_BA`, `SCRIPTB_BA`, and `SCRIPTZ_BA` access computed bus-address tables. Relocation macros include `HADDR_1`, `HADDR_2`, `RADDR_1`, `RADDR_2`, `SYM_GEN_PADDR_A`, `SYM_GEN_PADDR_B`, and relocation tag constants `RELOC_SOFTC`, `RELOC_LABEL_A`, `RELOC_REGISTER`, and `RELOC_LABEL_B`. `SCR_DATA_ZERO` reserves script data words.

## Control Flow
This header has no runtime execution. Its macro expansion drives how `sym_fw.c` generates offset tables and descriptors, and how script template headers encode relocatable references. Runtime relocation is performed later by `sym_fw_bind_script`.

## Dependencies
The header depends on `struct sym_hcb`, `struct Scsi_Host`, `struct sym_reg` register offsets through `REG`, and `offsetof`. It must stay synchronized with all firmware template structures that claim to contain the labels listed by the generator macros.

## Integration Points
Firmware template headers include or rely on these macros to mark labels and relocations. `sym_fw.c` uses the descriptor and offset structures to instantiate firmware entries. Host code uses the bus-address structures in `struct sym_hcb` through the `SCRIPTA_BA`/`SCRIPTB_BA`/`SCRIPTZ_BA` macros.

## Risks
Adding, removing, or renaming a label requires coordinated changes in script template structures, generator macros, offset structures, and any C code that references bus addresses. Relocation tag values occupy the high nibble of a 32-bit word; collisions with instruction/address encodings would break binding. `SCR_DATA_ZERO` must remain distinct from valid SCRIPTS opcodes.

## Test/Build Signals
Build validation should catch missing labels through `offsetof` errors when firmware structures diverge from generator lists. Runtime validation is indirect: firmware setup must compute sane bus addresses, relocation must complete without panics, and SCRIPTS execution must reach expected labels for selection, data transfer, negotiation, completion, and snoop-test flows.
