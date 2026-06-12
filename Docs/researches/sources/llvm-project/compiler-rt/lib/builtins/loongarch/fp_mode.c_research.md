# Research: sources/llvm-project/compiler-rt/lib/builtins/loongarch/fp_mode.c

## Purpose
LoongArch-specific implementation of the compiler-rt floating environment interface.

## Important APIs/Data Structures
Implements `__fe_getround` and `__fe_raise_inexact`. Defines LoongArch FCSR rounding-mode encodings and `LOONGARCH_INEXACT` status bit.

## Control Flow
When `__loongarch_frlen != 0`, `__fe_getround` reads FCSR0 using compiler-specific inline assembly, masks rounding bits, and maps them to `CRT_FE_*`. Without an FPU it returns nearest. `__fe_raise_inexact` reads FCSR and writes it back with the inexact bit set when an FPU is present.

## Dependencies
Includes `../fp_mode.h`; depends on LoongArch inline assembly mnemonics and separate Clang/GCC register spellings.

## Integration Points
Overrides generic `fp_mode.c` for LoongArch builtins that require real rounding-mode visibility or inexact signaling.

## Risks
Assembler syntax diverges between Clang and GCC. Soft-float/no-FPU builds must avoid illegal FCSR access. Incorrect bit masks would mis-handle all rounding-sensitive routines.

## Test/Build Signals
Build signal is target compilation for LoongArch hard-float and no-FPU configurations under Clang and GCC. Tests should set each rounding mode, call `__fe_getround`, and verify inexact flag setting.
