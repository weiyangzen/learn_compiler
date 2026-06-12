# Research: sources/linux/arch/s390/include/asm/debug.h

## Purpose
Declares the s390 in-kernel debug facility, including buffers, views, registration functions, and helper macros. It is both an API for subsystems and a description of the backing record format.

## Important APIs/Data Structures
- `struct __debug_entry`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct debug_view`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct debug_info`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct dentry`: named data layout or tagged type defined here and consumed by other s390 code.
- `debug_unregister()`: visible helper or internal step that shapes how callers use this file.
- `debug_set_level()`: visible helper or internal step that shapes how callers use this file.
- `debug_set_critical()`: visible helper or internal step that shapes how callers use this file.
- `debug_stop_all()`: visible helper or internal step that shapes how callers use this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- Direct includes: `<linux/string.h>`, `<linux/spinlock.h>`, `<linux/kernel.h>`, `<linux/time.h>`, `<linux/refcount.h>`, `<linux/fs.h>`, `<linux/init.h>`.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `debug_unregister`, `debug_set_level`, `debug_set_critical`, `debug_stop_all`, `struct __debug_entry`, `struct debug_view`, `struct debug_info`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- Small headers like this are easy to treat as trivial, but they still encode architecture assumptions that propagate widely.
- If a macro expands differently than callers expect, failures can appear far from the definition site.
- Coverage is usually indirect through the subsystems that include the header.

## Test/Build Signals
Compile-time signal is the macro surface, especially `_ASM_S390_DEBUG_H`, `DEBUG_MAX_LEVEL`, `DEBUG_OFF_LEVEL`, `DEBUG_FLUSH_ALL`. Structure layout is part of the validation story because consumers compile against these exact field definitions. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
