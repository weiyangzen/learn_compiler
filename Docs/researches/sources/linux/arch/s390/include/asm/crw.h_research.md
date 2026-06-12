# Research: sources/linux/arch/s390/include/asm/crw.h

## Purpose
Declares channel-report-word structures, constants, and handler registration. It is the architecture contract for processing channel subsystem event reports.

## Important APIs/Data Structures
- `struct crw`: named data layout or tagged type defined here and consumed by other s390 code.
- `crw_register_handler()`: visible helper or internal step that shapes how callers use this file.
- `crw_unregister_handler()`: visible helper or internal step that shapes how callers use this file.
- `crw_handle_channel_report()`: visible helper or internal step that shapes how callers use this file.
- `crw_wait_for_channel_report()`: visible helper or internal step that shapes how callers use this file.
- `_ASM_S390_CRW_H`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `NR_RSCS`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `CRW_RSC_MONITOR`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- Direct includes: `<linux/types.h>`.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `crw_register_handler`, `crw_unregister_handler`, `crw_handle_channel_report`, `crw_wait_for_channel_report`, `struct crw`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- Most structures mirror hardware formats, so endianness, packing, and reserved bits must remain stable.
- The header coordinates multiple subsystems and drivers, increasing the blast radius of API changes.
- Many entry points depend on privileged instructions or platform state that generic test environments do not exercise.

## Test/Build Signals
Compile-time signal is the macro surface, especially `_ASM_S390_CRW_H`, `NR_RSCS`, `CRW_RSC_MONITOR`, `CRW_RSC_SCH`. Structure layout is part of the validation story because consumers compile against these exact field definitions. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
