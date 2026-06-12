# Research: sources/linux/arch/powerpc/include/asm/svm.h

## Purpose
Secure Virtual Machine helpers that let PowerPC code detect secure-guest execution and select secure cache constructors. The header comment frames it as SVM helper functions.

## Important APIs/Data Structures
Key callable entry points include `is_secure_guest`, `dtl_cache_ctor`. Important compile-time constants/macros include `_ASM_POWERPC_SVM_H`, `get_dtl_cache_ctor`. Its direct include surface ties it to `asm/reg.h`.

## Control Flow
This header is mostly declarative, so control flow lives in its consumers. They include the file, call helpers such as `is_secure_guest`, `dtl_cache_ctor`, and use the macros and layouts here to decide the next low-level architecture step.

## Dependencies
Direct include dependencies are `asm/reg.h`. Conditional compilation is visibly shaped by `CONFIG_PPC_SVM`.

## Integration Points
The visible integration points are the out-of-line helpers declared here, especially `is_secure_guest`, `dtl_cache_ctor`, plus the subsystems that include this header for constants or layout definitions.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site.

## Test/Build Signals
The first build signal is whether the relevant configuration gates become active: `CONFIG_PPC_SVM`. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `is_secure_guest`, `dtl_cache_ctor`.
