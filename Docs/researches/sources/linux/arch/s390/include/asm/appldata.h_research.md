# Research: sources/linux/arch/s390/include/asm/appldata.h

## Purpose
Declares the parameter blocks and diagnose hooks used by the s390 application-data recording facility. The header packages the binary contract for starting, stopping, and identifying appldata records.

## Important APIs/Data Structures
- `struct appldata_parameter_list`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct appldata_product_id`: named data layout or tagged type defined here and consumed by other s390 code.
- `diag_stat_inc()`: visible helper or internal step that shapes how callers use this file.
- `_ASM_S390_APPLDATA_H`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `APPLDATA_START_INTERVAL_REC`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `APPLDATA_STOP_REC`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `APPLDATA_GEN_EVENT_REC`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `APPLDATA_START_CONFIG_REC`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- Direct includes: `<linux/io.h>`, `<asm/machine.h>`, `<asm/diag.h>`.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `diag_stat_inc`, `struct appldata_parameter_list`, `struct appldata_product_id`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- The file describes binary layouts or trap conventions that must stay aligned with hardware, firmware, or toolchain expectations.
- Consumers often assume field sizes and bit positions exactly, so structure packing or macro drift is high risk.
- Because the interface is architecture-specific, regressions are usually caught only on s390 hardware or emulation.

## Test/Build Signals
Compile-time signal is the macro surface, especially `_ASM_S390_APPLDATA_H`, `APPLDATA_START_INTERVAL_REC`, `APPLDATA_STOP_REC`, `APPLDATA_GEN_EVENT_REC`. Structure layout is part of the validation story because consumers compile against these exact field definitions. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
