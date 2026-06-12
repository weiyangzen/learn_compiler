# Research: sources/linux/arch/s390/include/asm/chsc.h

## Purpose
Declares channel-subsystem-call structures, notifications, and helper entry points. Drivers and infrastructure code use it to issue CHSC operations and subscribe to topology/change notifications.

## Important APIs/Data Structures
- `struct notifier_block`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct chsc_pnso_naid_l2`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct chsc_pnso_resume_token`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct chsc_pnso_naihdr`: named data layout or tagged type defined here and consumed by other s390 code.
- `chsc_notifier_register()`: visible helper or internal step that shapes how callers use this file.
- `chsc_notifier_unregister()`: visible helper or internal step that shapes how callers use this file.
- `_ASM_S390_CHSC_H`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `PNSO_OC_NET_BRIDGE_INFO`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- Direct includes: `<uapi/asm/chsc.h>`.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `chsc_notifier_register`, `chsc_notifier_unregister`, `struct notifier_block`, `struct chsc_pnso_naid_l2`, `struct chsc_pnso_resume_token`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- Most structures mirror hardware formats, so endianness, packing, and reserved bits must remain stable.
- The header coordinates multiple subsystems and drivers, increasing the blast radius of API changes.
- Many entry points depend on privileged instructions or platform state that generic test environments do not exercise.

## Test/Build Signals
Compile-time signal is the macro surface, especially `_ASM_S390_CHSC_H`, `PNSO_OC_NET_BRIDGE_INFO`, `PNSO_OC_NET_ADDR_INFO`. Structure layout is part of the validation story because consumers compile against these exact field definitions. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
