# Research: sources/linux/arch/arm64/kernel/reloc_test_syms.S

## Purpose
- Supplies assembly micro-tests for specific AArch64 relocation encodings used by `reloc_test_core.c`.
- Isolates each relocation form into a tiny callable function returning the relocated value or address.

## Important APIs/Data Structures
- Functions such as `absolute_data64`, `absolute_data32`, `absolute_data16`, `signed_movw`, `unsigned_movw`, `relative_adrp`, `relative_adrp_far`, `relative_adr`, `relative_data64`, `relative_data32`, and `relative_data16`.
- Inline relocation-bearing directives: `.quad`, `.long`, `.short`, `adr`, `adrp`, `movz`, and `movk` forms with relocation modifiers.

## Control Flow
- Each symbol is a leaf function that performs one relocation-bearing load or address-construction sequence and returns in `x0`.
- Relative-data tests load a PREL-like delta from inline data and add the current label address to reconstruct the final pointer.

## Dependencies
- Depends on symbols defined in `reloc_test_core.c` (`sym*_abs`, `sym64_rel`) and core kernel symbols such as `memstart_addr`.
- Uses standard arm64 linkage macros.

## Integration Points
- Linked with `reloc_test_core.c` into the relocation test module.
- Provides concrete relocation consumers for the relocation machinery and linker to resolve.

## Risks
- The file is tightly coupled to exact relocation semantics; assembler or linker behavior changes can break assumptions.
- Alignment and spacing are used intentionally to force certain relocation ranges (for example `relative_adrp_far`).

## Test/Build Signals
- Tested indirectly by `reloc_test_core.c` comparing function return values against expected addresses/constants.
- Build or assembly failures would immediately indicate relocation syntax or symbol issues.

