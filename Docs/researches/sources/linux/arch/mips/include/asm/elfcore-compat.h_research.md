# Research: sources/linux/arch/mips/include/asm/elfcore-compat.h

## Purpose
This header defines MIPS architecture-specific constants, types, and low-level interfaces. It captures ABI rules that the loader, core-dump code, and toolchain-facing logic must agree on.

## Important APIs/Data Structures
Key structs include `struct o32_elf_prstatus`, `struct compat_elf_prstatus_common`, `struct compat_elf_prstatus`. Typedef aliases include `compat_elf_gregset_t`. The macro surface is anchored by `PRSTATUS_SIZE`, `SET_PR_FPVALID`.

## Control Flow
There is no executable control flow in the header body. Downstream code derives behavior from macro-defined register fields, addresses, and feature selectors such as `PRSTATUS_SIZE`, `SET_PR_FPVALID`.

## Dependencies
Direct dependencies are kept minimal with local declarations and standard kernel types.

## Integration Points
ELF loading, compat handling, and core-dump code must stay consistent with these ABI definitions.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked.

## Test/Build Signals
The header is 29 lines long, which suggests how much low-level contract surface downstream builds need to parse. Because the file is mostly declarative, useful validation comes from successful architecture builds plus runtime bring-up on the relevant platform family.
