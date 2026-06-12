# Research: sources/linux/arch/arm64/include/asm/alternative.h

## Purpose
This header defines the C-visible data structures and runtime APIs for arm64 alternative instruction patching. It complements `alternative-macros.h` by describing the metadata format and the functions that apply alternatives during boot or module load.

## Important APIs/Data Structures
- `struct alt_instr` is the core metadata record containing original/replacement offsets, capability ID, and instruction lengths.
- `alternative_cb_t` defines the callback signature used by callback-based alternatives.
- Runtime entry points are `apply_boot_alternatives`, `apply_alternatives_all`, `alternative_is_applied`, `apply_alternatives_module`, and `alt_cb_patch_nops`.

## Control Flow
- This header contains no algorithmic implementation, but it defines the public control points for alternative application at boot and module load time.
- `apply_alternatives_module` is stubbed to `0` when modules are disabled, preserving callers without extra `#ifdef`s.

## Dependencies
- Includes `asm/alternative-macros.h` unconditionally so both the metadata structure and macro layer stay paired.
- In C mode, depends on `linux/init.h`, `linux/types.h`, and `linux/stddef.h`.

## Integration Points
- Used by low-level arm64 code that wants to query whether a capability-specific patch has been applied.
- Supports both built-in and modular code paths through the module-specific helper.
- `alt_cb_patch_nops` is a generic callback used by helper macros such as capability-optimized branch checks.

## Risks
- `struct alt_instr` layout is part of an implicit ABI with the assembler-emitted `.altinstructions` section; any field change must be mirrored everywhere.
- Incorrect use of `alternative_is_applied` could lead to logic diverging from the actual patched instruction stream.

## Test/Build Signals
- Build-time validation comes from widespread inclusion by low-level arm64 code.
- Runtime validation occurs during boot/module alternative application and through feature-dependent behavior across the architecture.
