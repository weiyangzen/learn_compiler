# Research: sources/linux/arch/riscv/kernel/vendor_extensions/mips.c

## Purpose
Defines the Linux-recognized MIPS vendor extension table for RISC-V vendor ISA discovery.

## Important APIs/Data Structures
- `riscv_isa_vendor_ext_mips[]`: contains `xmipsexectl`.
- `riscv_isa_vendor_ext_list_mips`: exported data-list object consumed by common vendor-extension code.

## Control Flow
- Static table construction only; there is no executable path in this file.
- Kbuild inclusion determines whether the MIPS vendor descriptor is present in the final kernel.

## Dependencies
- Uses common cpufeature/vendor-extension definitions plus `asm/vendor_extensions/mips.h`.
- Relied on by the paired hwprobe file for per-hart bitmap interpretation.

## Integration Points
- Selected by `vendor_extensions.c` for vendor lookup and by `mips_hwprobe.c` for user-visible hwprobe reporting.

## Risks
- Single-entry tables are straightforward, but enum drift between headers and this descriptor would break lookup/reporting consistency.

## Test/Build Signals
- Compiled under `CONFIG_RISCV_ISA_VENDOR_EXT_MIPS`.
- Build completeness is indirectly validated by the common registry and hwprobe object linking successfully.
