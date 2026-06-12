# Research: sources/linux/arch/s390/include/asm/bug.h

## Purpose
Defines how BUG and WARN sites are emitted on s390, including monitor-code encodings and metadata generation. It is part ABI, part diagnostics, and tightly coupled to trap handling.

## Important APIs/Data Structures
- `struct bug_entry`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct arch_va_list`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct pt_regs`: named data layout or tagged type defined here and consumed by other s390 code.
- `__WARN_trap()`: visible helper or internal step that shapes how callers use this file.
- `_ASM_S390_BUG_H`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `MONCODE_BUG`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `MONCODE_BUG_ARG`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `__BUG_ENTRY_VERBOSE`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- Direct includes: `<linux/compiler.h>`, `<linux/const.h>`, `<asm-generic/bug.h>`.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `__WARN_trap`, `struct bug_entry`, `struct arch_va_list`, `struct pt_regs`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- The file describes binary layouts or trap conventions that must stay aligned with hardware, firmware, or toolchain expectations.
- Consumers often assume field sizes and bit positions exactly, so structure packing or macro drift is high risk.
- Because the interface is architecture-specific, regressions are usually caught only on s390 hardware or emulation.

## Test/Build Signals
Compile-time signal is the macro surface, especially `_ASM_S390_BUG_H`, `MONCODE_BUG`, `MONCODE_BUG_ARG`, `__BUG_ENTRY_VERBOSE`. Structure layout is part of the validation story because consumers compile against these exact field definitions. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
