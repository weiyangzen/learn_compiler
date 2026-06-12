# Research: sources/linux/arch/s390/include/asm/asce.h

## Purpose
Contains helpers for manipulating the Address-Space-Control Element context and the related control-register state. It is used by context-switch and entry code that needs to switch address spaces safely.

## Important APIs/Data Structures
- `local_irq_save()`: visible helper or internal step that shapes how callers use this file.
- `local_ctl_load()`: visible helper or internal step that shapes how callers use this file.
- `set_thread_flag()`: visible helper or internal step that shapes how callers use this file.
- `local_irq_restore()`: visible helper or internal step that shapes how callers use this file.
- `clear_thread_flag()`: visible helper or internal step that shapes how callers use this file.
- `_ASM_S390_ASCE_H`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- Direct includes: `<linux/thread_info.h>`, `<linux/irqflags.h>`, `<asm/lowcore.h>`, `<asm/ctlreg.h>`.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `local_irq_save`, `local_ctl_load`, `set_thread_flag`, `local_irq_restore`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- Translation and control-register helpers are tightly coupled to low-level entry/MM code, making misuse catastrophic rather than recoverable.
- Bitfield mistakes can be silent until a rare address-space or fault path executes.
- Some helpers manipulate interrupt or preemption state, so call-site context rules matter.

## Test/Build Signals
Compile-time signal is the macro surface, especially `_ASM_S390_ASCE_H`. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
