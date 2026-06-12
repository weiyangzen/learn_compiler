# Research: sources/linux/arch/s390/include/asm/extmem.h

## Purpose
Declares external-memory/DCSS segment management entry points. Consumers use it to load, unload, save, and modify shared memory segments provided outside normal RAM.

## Important APIs/Data Structures
- `segment_load()`: visible helper or internal step that shapes how callers use this file.
- `segment_unload()`: visible helper or internal step that shapes how callers use this file.
- `segment_save()`: visible helper or internal step that shapes how callers use this file.
- `segment_type()`: visible helper or internal step that shapes how callers use this file.
- `segment_modify_shared()`: visible helper or internal step that shapes how callers use this file.
- `segment_warning()`: visible helper or internal step that shapes how callers use this file.
- `_ASM_S390X_DCSS_H`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `MAX_DCSS_ADDR`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- No direct includes; the file is largely self-contained and intended to be included from already-prepared compilation units.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `segment_load`, `segment_unload`, `segment_save`, `segment_type`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- Translation and control-register helpers are tightly coupled to low-level entry/MM code, making misuse catastrophic rather than recoverable.
- Bitfield mistakes can be silent until a rare address-space or fault path executes.
- Some helpers manipulate interrupt or preemption state, so call-site context rules matter.

## Test/Build Signals
Compile-time signal is the macro surface, especially `_ASM_S390X_DCSS_H`, `MAX_DCSS_ADDR`, `SEG_TYPE_SW`, `SEG_TYPE_EW`. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
