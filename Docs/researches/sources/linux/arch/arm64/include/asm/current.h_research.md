# Research: sources/linux/arch/arm64/include/asm/current.h

## Purpose
Defines how arm64 obtains the current task pointer by reading `sp_el0`.

## Important APIs/Data Structures
- Structs: `task_struct`.
- Important macros/constants: `__ASM_CURRENT_H`, `current`.

## Control Flow
The inline `get_current()` path is intentionally tiny so the compiler can cache the value and callers get a cheap current-task lookup.

## Dependencies
- Direct header dependencies: `<linux/compiler.h>`.
- Supports assembly-specific inclusion paths, so callers must include it from the correct language context.

## Integration Points
Used pervasively across the architecture and generic code through the `current` macro.

## Risks
Any change here affects nearly every execution context, so the implementation must stay minimal and architecture-correct.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target. It has split C/assembly inclusion paths, so one common failure mode is using it from the wrong compilation context.
