# Research: sources/libunwind/src/ptrace/_UPT_reg_offset.c

## Purpose
Defines the large register-number-to-ptrace-offset table used by libunwind-ptrace across many target architectures. It is effectively a kernel-ABI compatibility matrix.

## Important APIs/Data Structures
Core data structure is `const int _UPT_reg_offset[UNW_REG_LAST + 1]`. It uses raw offsets, `offsetof(...)`, and target-specific constants such as `PT_R*`, `PT_FPR0`, `PT_VR0`, or `LOONGARCH_EF_*` depending on the architecture branch.

## Control Flow
Compile-time only: preprocessor branches select a target architecture block, then macros or direct initializers fill the table. PowerPC uses helper macros to generate repetitive GPR/FPR/VR sections; IA64 encodes many unsupported entries as `-1`; RISC-V uses XLEN-derived slot sizes.

## Dependencies
Depends on `_UPT_internal.h`, `<stddef.h>`, and several low-level host architecture headers such as `<asm/ptrace.h>`, `<asm/ptrace_offsets.h>`, or `<asm/reg.h>`.

## Integration Points
Consumed by `_UPT_access_reg()` and `_UPT_access_fpreg()` to translate libunwind register enums into host ptrace offsets.

## Risks
Risk is very high because one bad constant can silently corrupt remote register access. The file also multiplexes many architectures, so some branches can drift without affecting others at build time.

## Test/Build Signals
Build signal is strong because unsupported architectures hit `#error` and missing constants fail compilation. Runtime signal requires per-architecture register round-trip tests.
