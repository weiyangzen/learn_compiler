# Research: sources/linux/arch/mips/tools/Makefile

## Purpose
Defines build composition for `sources/linux/arch/mips/tools/Makefile` by selecting objects, subdirectories, tool targets, or architecture-specific flags that decide which code is compiled and how artifacts are produced.

## Important APIs/Data Structures
- `hostprogs` = `elf-entry`
- `PHONY` = `elf-entry`
- `hostprogs` = `loongson3-llsc-check`
- `PHONY` = `loongson3-llsc-check`

## Control Flow
- Build flow is declarative rather than procedural: `hostprogs` drives `elf-entry`; `PHONY` drives `elf-entry`; `hostprogs` drives `loongson3-llsc-check`; `PHONY` drives `loongson3-llsc-check`.
- Visible rule edges: `hostprogs` <- `= elf-entry`; `PHONY += elf-entry
elf-entry` <- `$(obj)/elf-entry`; `hostprogs += loongson3-llsc-check
PHONY += loongson3-llsc-check
loongson3-llsc-check` <- `$(obj)/loongson3-llsc-check`.

## Dependencies
- Dependencies are mostly implicit in the source form and build placement of this file.

## Integration Points
- Build integration: `hostprogs` attaches `elf-entry` to the active build graph.
- Build integration: `hostprogs` attaches `loongson3-llsc-check` to the active build graph.

## Risks
- Small metadata mistakes here can remove whole objects from the build or select incompatible feature combinations without obvious local errors.

## Test/Build Signals
- Build participation is explicit through `hostprogs`.
- For host tools, successful compilation and correct processing of representative ELF inputs are the relevant build signals.
- Build wiring is visible in the file itself, which makes `make` graph regressions easier to spot than pure runtime-only defects.
