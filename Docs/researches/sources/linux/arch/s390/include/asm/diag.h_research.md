# Research: sources/linux/arch/s390/include/asm/diag.h

## Purpose
Collects wrappers, statistics hooks, and structure definitions for many s390 DIAG hypervisor/service instructions. It is the shared instruction-level interface used by multiple hypervisor and platform features.

## Important APIs/Data Structures
- `enum diag_stat_enum`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct hypfs_diag0c_entry`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct diag210`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct diag8c`: named data layout or tagged type defined here and consumed by other s390 code.
- `diag_stat_inc()`: visible helper or internal step that shapes how callers use this file.
- `diag_stat_inc_norecursion()`: visible helper or internal step that shapes how callers use this file.
- `diag0c()`: visible helper or internal step that shapes how callers use this file.
- `diag14()`: visible helper or internal step that shapes how callers use this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- Direct includes: `<linux/if_ether.h>`, `<linux/percpu.h>`, `<asm/asm-extable.h>`, `<asm/sclp.h>`, `<asm/cio.h>`.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `diag_stat_inc`, `diag_stat_inc_norecursion`, `diag0c`, `diag14`, `enum diag_stat_enum`, `struct hypfs_diag0c_entry`, `struct diag210`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- The file describes binary layouts or trap conventions that must stay aligned with hardware, firmware, or toolchain expectations.
- Consumers often assume field sizes and bit positions exactly, so structure packing or macro drift is high risk.
- Because the interface is architecture-specific, regressions are usually caught only on s390 hardware or emulation.

## Test/Build Signals
Compile-time signal is the macro surface, especially `_ASM_S390_DIAG_H`, `DIAG204_LPAR_PHYS_FLG`, `DIAG204_LPAR_NAME_LEN`, `DIAG204_CPU_NAME_LEN`. Structure layout is part of the validation story because consumers compile against these exact field definitions. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
