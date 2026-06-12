# Research: sources/linux/arch/s390/include/asm/extable.h

## Purpose
Defines the C-visible exception-table entry format and handler hooks for s390. It connects the metadata emitted by asm/C annotations to the runtime fault-fixup machinery.

## Important APIs/Data Structures
- `struct exception_table_entry`: named data layout or tagged type defined here and consumed by other s390 code.
- `ex_handler_bpf()`: visible helper or internal step that shapes how callers use this file.
- `fixup_exception()`: visible helper or internal step that shapes how callers use this file.
- `__S390_EXTABLE_H`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `ARCH_HAS_RELATIVE_EXTABLE`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `swap_ex_entry_fixup`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- Direct includes: `<asm/ptrace.h>`, `<linux/compiler.h>`.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `ex_handler_bpf`, `fixup_exception`, `struct exception_table_entry`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- Translation and control-register helpers are tightly coupled to low-level entry/MM code, making misuse catastrophic rather than recoverable.
- Bitfield mistakes can be silent until a rare address-space or fault path executes.
- Some helpers manipulate interrupt or preemption state, so call-site context rules matter.

## Test/Build Signals
Compile-time signal is the macro surface, especially `__S390_EXTABLE_H`, `ARCH_HAS_RELATIVE_EXTABLE`, `swap_ex_entry_fixup`. Structure layout is part of the validation story because consumers compile against these exact field definitions. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
