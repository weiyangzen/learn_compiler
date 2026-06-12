# Research: sources/linux/arch/s390/include/asm/cpu_mf.h

## Purpose
Describes the CPU Measurement Facility data records and helper wrappers around related instructions. It is the typed interface for performance-monitoring consumers on s390.

## Important APIs/Data Structures
- `struct cpumf_ctr_info`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct hws_qsi_info_block`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct hws_lsctl_request_block`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct hws_basic_entry`: named data layout or tagged type defined here and consumed by other s390 code.
- `test_facility()`: visible helper or internal step that shapes how callers use this file.
- `CC_TRANSFORM()`: visible helper or internal step that shapes how callers use this file.
- `kmsan_unpoison_memory()`: visible helper or internal step that shapes how callers use this file.
- `_ASM_S390_CPU_MF_H`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- Direct includes: `<linux/errno.h>`, `<linux/kmsan-checks.h>`, `<asm/asm-extable.h>`, `<asm/facility.h>`, `<asm/asm.h>`.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `test_facility`, `CC_TRANSFORM`, `kmsan_unpoison_memory`, `struct cpumf_ctr_info`, `struct hws_qsi_info_block`, `struct hws_lsctl_request_block`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- The file describes binary layouts or trap conventions that must stay aligned with hardware, firmware, or toolchain expectations.
- Consumers often assume field sizes and bit positions exactly, so structure packing or macro drift is high risk.
- Because the interface is architecture-specific, regressions are usually caught only on s390 hardware or emulation.

## Test/Build Signals
Compile-time signal is the macro surface, especially `_ASM_S390_CPU_MF_H`, `CPU_MF_INT_SF_IAE`, `CPU_MF_INT_SF_ISE`, `CPU_MF_INT_SF_PRA`. Structure layout is part of the validation story because consumers compile against these exact field definitions. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
