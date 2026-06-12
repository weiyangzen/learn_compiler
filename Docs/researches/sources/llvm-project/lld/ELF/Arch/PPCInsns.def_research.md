# Research: sources/llvm-project/lld/ELF/Arch/PPCInsns.def

## Purpose

This definition file lists PowerPC load/store instruction mappings used by the PPC64 backend to convert legacy TOC/GOT access patterns into prefixed PC-relative Power10 instruction forms. It is macro-driven and intentionally has no standalone C++ declarations beyond the `PCREL_OPT` invocations.

## Important APIs/Data Structures

- The file requires the including source to define `PCREL_OPT(Legacy, PCRel, InsnMask)`.
- Each row maps a legacy instruction mnemonic enum to a prefixed PC-relative mnemonic enum and a mask policy.
- Mask policies referenced by rows are `OPC_AND_RST`, `ONLY_RST`, and `ST_STX28_TO5`.
- The pseudo-row `PCREL_OPT(NOINSN, NOINSN, NOMASK)` gives callers a sentinel mapping.

## Control Flow

The file is included by `PPC64.cpp` multiple times with different `PCREL_OPT` definitions:

- To check whether a decoded legacy instruction is in the supported conversion set.
- To map a `PPCLegacyInsn` enumerator to a `PPCPrefixedInsn` enumerator.
- To map a `PPCLegacyInsn` enumerator to the mask used when preserving operands in the converted prefixed instruction.

The rows cover scalar integer loads/stores, floating-point loads/stores, vector/scalar extension loads/stores, and paired/vector forms such as `LXV`, `STXV`, `LXVP`, and `STXVP`.

## Dependencies

This file depends entirely on its includer. `PPC64.cpp` provides the `PPCLegacyInsn`, `PPCPrefixedInsn`, and `LegacyToPrefixMask` enum values named by each row. The preprocessor guard emits an error if `PCREL_OPT` is not defined.

## Integration Points

`PPCInsns.def` feeds PPC64 PC-relative optimization for `R_PPC64_PCREL_OPT`. When `relaxGot` recognizes an access instruction after a relaxed GOT PC-relative relocation, these mappings determine whether the two-instruction sequence can be folded into one prefixed PC-relative load/store and a `nop`.

## Risks

- This is a table-driven contract with `PPC64.cpp`; renaming enum values or adding instruction support in only one side will break builds or miss optimizations.
- Missing instructions cause `R_PPC64_PCREL_OPT` relaxation to reject or diagnose otherwise possible conversions.
- Mask choice is instruction-specific. The `ST_STX28_TO5` case is especially sensitive because one operand bit moves position during conversion.
- Because the file is included multiple times, it must remain side-effect-free except for `PCREL_OPT` rows.

## Test/Build Signals

Builds will fail immediately if included without `PCREL_OPT` or if a row names a missing enum value. Behavioral tests should exercise PPC64 PC-relative optimization for representative rows from each mask class, including scalar loads/stores, DS/DQ-like forms, vector forms, and the special bit-moving store/vector cases.
