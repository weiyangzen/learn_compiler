# Research: sources/linux/arch/x86/Kconfig.assembler

## Purpose
This file is a tiny Kconfig probe for x86 assembler support. It records whether the assembler accepts the `wrussq` instruction so later code can gate features on actual toolchain capability instead of assuming support.

## Important APIs/Data Structures
- `config AS_WRUSS` is the only symbol.
- `$(as-instr64,wrussq %rax$(comma)(%rbx))` is the key mechanism; it performs an assembler feature test during configuration.

## Control Flow
- Kconfig evaluates the `as-instr64` probe.
- If the assembler accepts the instruction, `AS_WRUSS` becomes `y`; otherwise it stays unset.
- Other Kconfig files or build logic can then depend on `AS_WRUSS`.

## Dependencies
- The file depends on Kconfig’s toolchain test helper machinery and specifically on a 64-bit assembler probe path.
- It is sourced from the top-level `arch/x86/Kconfig`.

## Integration Points
- Any x86 feature using WRUSS-class instructions can depend on this symbol to avoid build breaks on older binutils or LLVM integrated assembler versions.
- This file is part of the broader toolchain capability layer alongside compiler capability symbols defined elsewhere.

## Risks
- Because the file is so small, its main risk is hidden coupling: removing or renaming the symbol would break downstream `depends on AS_WRUSS` users.
- Toolchain probes can differ across cross-compilation environments, so configuration results may vary by assembler rather than kernel source alone.

## Test/Build Signals
- A config run that toggles `AS_WRUSS` appropriately across toolchains is the primary signal.
- Any source guarded by this symbol should compile only when the probe succeeds, making downstream build success a secondary validation signal.
