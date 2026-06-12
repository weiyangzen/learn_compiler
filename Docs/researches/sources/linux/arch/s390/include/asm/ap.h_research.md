# Research: sources/linux/arch/s390/include/asm/ap.h

## Purpose
Collects adjunct-processor queue encodings, status structures, and control definitions. Consumers use it to talk to AP queues and decode hardware queue state without hardcoding instruction formats in drivers.

## Important APIs/Data Structures
- `struct ap_queue_status`: named data layout or tagged type defined here and consumed by other s390 code.
- `union ap_queue_status_reg`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct ap_tapq_hwinfo`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct ap_config_info`: named data layout or tagged type defined here and consumed by other s390 code.
- `ap_tapq()`: visible helper or internal step that shapes how callers use this file.
- `_ASM_S390_AP_H_`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `AP_MKQID`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `AP_QID_CARD`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- Direct includes: `<linux/io.h>`, `<asm/asm-extable.h>`.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `ap_tapq`, `struct ap_queue_status`, `union ap_queue_status_reg`, `struct ap_tapq_hwinfo`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- Most structures mirror hardware formats, so endianness, packing, and reserved bits must remain stable.
- The header coordinates multiple subsystems and drivers, increasing the blast radius of API changes.
- Many entry points depend on privileged instructions or platform state that generic test environments do not exercise.

## Test/Build Signals
Compile-time signal is the macro surface, especially `_ASM_S390_AP_H_`, `AP_MKQID`, `AP_QID_CARD`, `AP_QID_QUEUE`. Structure layout is part of the validation story because consumers compile against these exact field definitions. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
