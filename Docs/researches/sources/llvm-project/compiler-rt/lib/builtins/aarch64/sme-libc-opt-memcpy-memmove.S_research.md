# Research: sources/llvm-project/compiler-rt/lib/builtins/aarch64/sme-libc-opt-memcpy-memmove.S

## Purpose
Implements optimized non-SVE AArch64 assembly for SME streaming-compatible `memcpy` and `memmove` helper symbols.

## Important APIs/Data Structures
Exports `__arm_sc_memcpy` and aliases `__arm_sc_memmove` to it when `__ARM_FEATURE_SVE` is not defined. Register aliases map `x0` destination, `x1` source, `x2` count, temporaries for start/end pointers, and paired 64-bit transfer registers.

## Control Flow
The routine handles small copies with byte/word/doubleword/tail cases, medium copies up to 128 bytes with paired loads/stores, long forward copies with 64-byte loops, and overlapping backward copies when destination lies inside the source range. It returns the original destination in `x0`.

## Dependencies
Includes `../assembly.h` and depends on AArch64 integer load/store-pair instructions. It is explicitly excluded when SVE is enabled so the SVE version can take over.

## Integration Points
Integrated as the optimized backend for `sme-libc-memcpy-memmove.c` symbols in non-SVE AArch64 builds, including memmove overlap semantics.

## Risks
Risks include overlap boundary mistakes, unaligned access behavior, register aliasing errors where argument registers are reused as temporaries, and maintaining exact return value semantics.

## Test/Build Signals
Build signals come from the compiler-rt builtins build selecting this file for the matching target/feature macros, plus unit or ABI tests that link the exported runtime symbol and compare libgcc-compatible behavior. Assembly files also depend on assembler support for the selected ARM/AArch64 ISA extensions, code-state directives, and unwind/property metadata.
