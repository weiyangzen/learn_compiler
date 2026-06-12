# Research: sources/linux/include/linux/mtd/onenand_regs.h

## Purpose
Defines OneNAND memory-map offsets, register addresses, command codes, device ID bitfields, system configuration bits, controller status bits, interrupt bits, ECC status fields, and lock/OTP constants.

## Important APIs/data structures
`ONENAND_MEMORY_MAP()` converts logical register indices to address offsets. Register macros cover BootRAM/DataRAM/SpareRAM, ID and configuration registers, start-address registers, command/control/status, ECC result registers, and write-protect status. Command macros include read, OOB read, program, cache/2x program, lock/unlock, erase, reset, OTP, and Flex-OneNAND commands. Bit masks describe DDP, density, MLC, FPA/FSA/BSA/BSC fields, SysCfg1 timing/ECC/interrupt bits, interrupt causes, ECC sectors, lock state, and OTP areas.

Local declaration scan: 138 macros, 0 struct declarations, 0 enum declarations. Notable declarations include no named local structs or enums detected by the simple scan.

## Control flow
OneNAND drivers write start-address and buffer registers, issue command codes, poll interrupt/status bits, inspect ECC status, and update lock/OTP state using these constants.

## Dependencies
Standalone preprocessor header consumed by `onenand.h` and OneNAND implementation files; it depends only on kernel integer/bit-expression syntax from the including context. Direct include scan: none.

## Integration points
This is the hardware ABI for OneNAND controller code and the OneNAND MTD core.

## Risks
Register numbers are hardware-defined and must not be renumbered. Some macros encode shifted fields rather than raw values; mixing field positions can break addressing or status interpretation.

## Test/build signals
Build signals are OneNAND driver compilation. Runtime signals include command completion interrupts, expected ECC status, correct lock/OTP behavior, and geometry decoded from device ID bits.
