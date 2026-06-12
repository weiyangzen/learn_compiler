# Research: sources/linux/arch/um/kernel/vmlinux.lds.S

## Purpose
- Assembles the top-level UML linker script by including the UML layout fragment and dynamic-link additions.

## Important APIs/Data Structures
- Relevant macros or build constants: `RUNTIME_DISCARD_EXIT`.

## Control Flow
- The file simply composes the final UML linker script from `uml.lds.S` plus dynamic-link additions and enables runtime exit-section discard behavior.

## Dependencies
- Direct includes reference: `"uml.lds.S"`, `"dyn.lds.S"`.
- This file sits on the kernel-facing side of UML and depends on Linux core subsystems plus the host adapter APIs exposed through `os.h`/SKAS helpers.

## Integration Points
- The file is a glue layer in UML, so its value is mostly at subsystem boundaries rather than as a standalone algorithm.

## Risks
- A small-looking build-script or linker-script edit can silently affect many unrelated objects because the scope is architectural rather than local.

## Test/Build Signals
- Primary validation is successful compilation and linkage of UML-related targets that consume this file.
