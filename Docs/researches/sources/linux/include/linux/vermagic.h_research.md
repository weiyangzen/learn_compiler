# Research: sources/linux/include/linux/vermagic.h

## Purpose
Builds the module version magic string used to reject modules compiled for incompatible kernel configurations. It encodes release, SMP, preemption, module unload, modversions, architecture, and randstruct state.

## Important APIs/Data Structures
Defines component macros such as `MODULE_VERMAGIC_SMP`, `MODULE_VERMAGIC_PREEMPT`, `MODULE_VERMAGIC_MODULE_UNLOAD`, `MODULE_VERMAGIC_MODVERSIONS`, `MODULE_RANDSTRUCT`, and the final `VERMAGIC_STRING`.

## Control Flow
During module build, these macros expand according to Kconfig and generated headers into a literal string embedded in the module. Module loading compares that string against the running kernel's expectations.

## Dependencies
Includes `generated/utsrelease.h` and `asm/vermagic.h`, and depends on configuration macros for SMP, preemption, module unload, modversions, and randstruct hashing.

## Integration Points
Used by the module build system and module loader as a coarse compatibility guard before linking module code into the kernel.

## Risks
Missing a configuration component can allow incompatible modules to load; adding or changing components can reject existing modules. Architecture vermagic must stay in sync with arch ABI constraints. Randstruct hash exposure must match hardening expectations.

## Test/Build Signals
Build signals are external and in-tree module builds. Runtime validation includes loading matching modules, rejecting mismatched release/config modules, and checking `modinfo vermagic` output.
