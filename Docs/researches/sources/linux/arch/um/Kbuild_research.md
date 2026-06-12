# Research: sources/linux/arch/um/Kbuild

## Purpose
Lists the top-level subdirectories built for the User-Mode Linux architecture.

## Important APIs/Data Structures
- Kbuild entries: `kernel/`, `drivers/`, and `os-Linux/` in `obj-y`.

## Control Flow
- Declarative only: Kbuild descends into the listed directories to assemble the UML architecture support tree.

## Dependencies
- Depends on the UML build selecting `arch/um` as the active architecture subtree.

## Integration Points
- Serves as the root build fan-out for the UML architecture rather than SPARC runtime code.

## Risks
- Editing this file changes the UML build graph globally, so a one-line change can drop an entire subsystem from the architecture build.

## Test/Build Signals
- Build signal is Kbuild descending into the expected UML subdirectories and producing the corresponding objects.
