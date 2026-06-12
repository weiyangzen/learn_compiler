# Research: sources/linux/arch/nios2/boot/compressed/Makefile

## Purpose
Defines build composition for `sources/linux/arch/nios2/boot/compressed/Makefile` by selecting objects, subdirectories, tool targets, or architecture-specific flags that decide which code is compiled and how artifacts are produced.

## Important APIs/Data Structures
- `targets` = `vmlinux head.o misc.o piggy.o vmlinux.lds`
- `asflags-y` = `OBJECTS = $(obj)/head.o $(obj)/misc.o`
- `LDFLAGS_vmlinux` = `-T`
- `LDFLAGS_piggy.o` = `-r --format binary --oformat elf32-littlenios2 -T`

## Control Flow
- Build flow is declarative rather than procedural: `targets` drives `vmlinux head.o misc.o piggy.o vmlinux.lds`; `LDFLAGS_vmlinux` drives `-T`; `LDFLAGS_piggy.o` drives `-r --format binary --oformat elf32-littlenios2 -T`.
- Visible rule edges: `targets` <- `= vmlinux head.o misc.o piggy.o vmlinux.lds`; `asflags-y` <- `=`; `OBJECTS = $(obj)/head.o $(obj)/misc.o

LDFLAGS_vmlinux` <- `= -T`; `$(obj)/vmlinux` <- `$(obj)/vmlinux.lds $(OBJECTS) $(obj)/piggy.o FORCE`.

## Dependencies
- Dependencies are mostly implicit in the source form and build placement of this file.

## Integration Points
- Build integration: `targets` attaches `vmlinux head.o misc.o piggy.o vmlinux.lds` to the active build graph.

## Risks
- Small metadata mistakes here can remove whole objects from the build or select incompatible feature combinations without obvious local errors.
- Early boot code runs before normal debugging and memory services exist, so stack, relocation, and decompression mistakes are hard to observe and recover from.

## Test/Build Signals
- Build participation is explicit through `targets`, `LDFLAGS_vmlinux`, `LDFLAGS_piggy.o`.
