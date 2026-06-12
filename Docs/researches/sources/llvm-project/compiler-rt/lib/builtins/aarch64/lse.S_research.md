# Research: sources/llvm-project/compiler-rt/lib/builtins/aarch64/lse.S

## Purpose
Defines template assembly for AArch64 Large System Extensions atomic helper routines, with LL/SC fallbacks when LSE is unavailable at runtime or assembler time.

## Important APIs/Data Structures
The file is parameterized by preprocessor definitions such as `SIZE`, `MODEL`, and operation selectors `L_cas`, `L_swp`, `L_ldadd`, `L_ldclr`, `L_ldeor`, and `L_ldset`. It synthesizes names like `__aarch64_<op><size>_<memory-order>` and configures suffixes for relaxed, acquire, release, acquire-release, and sync variants.

## Control Flow
Macro setup chooses register width, instruction suffixes, barriers, and fallback load/store-exclusive operations. `JUMP_IF_NOT_LSE` branches to fallback when runtime features lack LSE. CAS, SWP, and LDOP sections either emit real LSE instructions or `.inst` encodings, then provide loops using `ldxr/stxr` or pair-exclusive operations as fallback.

## Dependencies
Includes `assembly.h`, uses AArch64 feature state such as `__aarch64_have_lse_atomics` off Apple, and depends on target macros `__aarch64__`/`__arm64ec__`, `HAS_ASM_LSE`, `SIZE`, and `MODEL` supplied by the build.

## Integration Points
Integrated by compiling this file multiple times with different macro definitions to produce the full atomic helper symbol matrix used by compiler-generated atomic operations.

## Risks
Risks include subtle memory-order mismatches, broken runtime feature detection, assembler incompatibility with LSE mnemonics, and register-clobber mistakes in fallback loops. 16-byte CASP behavior is especially ABI-sensitive.

## Test/Build Signals
Build signals are the generated object variants for each size/model/op combination and assembler support for LSE or `.inst` encodings. Tests should compare atomic semantics under forced LSE and forced LL/SC fallback paths, including contention.
