# Research: sources/linux/arch/s390/include/asm/ctlreg.h

## Purpose
Provides typed layouts and helpers for s390 control registers. It is one of the key architecture headers because many subsystems need to read, modify, or restore control-register state safely.

## Important APIs/Data Structures
- `struct ctlreg`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct addrtype`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct lowcore`: named data layout or tagged type defined here and consumed by other s390 code.
- `union ctlreg0`: named data layout or tagged type defined here and consumed by other s390 code.
- `local_ctl_store()`: visible helper or internal step that shapes how callers use this file.
- `local_ctl_load()`: visible helper or internal step that shapes how callers use this file.
- `system_ctlreg_lock()`: visible helper or internal step that shapes how callers use this file.
- `system_ctlreg_unlock()`: visible helper or internal step that shapes how callers use this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- Direct includes: `<linux/bits.h>`, `<linux/bug.h>`.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `local_ctl_store`, `local_ctl_load`, `system_ctlreg_lock`, `system_ctlreg_unlock`, `struct ctlreg`, `struct addrtype`, `struct lowcore`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- Translation and control-register helpers are tightly coupled to low-level entry/MM code, making misuse catastrophic rather than recoverable.
- Bitfield mistakes can be silent until a rare address-space or fault path executes.
- Some helpers manipulate interrupt or preemption state, so call-site context rules matter.

## Test/Build Signals
Compile-time signal is the macro surface, especially `__ASM_S390_CTLREG_H`, `CR0_TRANSACTIONAL_EXECUTION_BIT`, `CR0_CLOCK_COMPARATOR_SIGN_BIT`, `CR0_CRYPTOGRAPHY_COUNTER_BIT`. Structure layout is part of the validation story because consumers compile against these exact field definitions. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
