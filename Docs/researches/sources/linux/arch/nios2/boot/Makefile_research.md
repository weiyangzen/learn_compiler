# Research: sources/linux/arch/nios2/boot/Makefile

## Purpose
Defines build composition for `sources/linux/arch/nios2/boot/Makefile` by selecting objects, subdirectories, tool targets, or architecture-specific flags that decide which code is compiled and how artifacts are produced.

## Important APIs/Data Structures
- `UIMAGE_LOADADDR` = `$(shell $(NM) vmlinux | awk '$$NF == "_stext" {print $$1}')`
- `UIMAGE_ENTRYADDR` = `$(shell $(NM) vmlinux | awk '$$NF == "_start" {print $$1}')`
- `UIMAGE_COMPRESSION` = `gzip`
- `OBJCOPYFLAGS_vmlinux.bin` = `-O binary`
- `targets` = `vmlinux.bin vmlinux.gz vmImage`

## Control Flow
- Build flow is declarative rather than procedural: `targets` drives `vmlinux.bin vmlinux.gz vmImage`.
- Visible rule edges: `UIMAGE_LOADADDR = $(shell $(NM) vmlinux | awk '$$NF == "_stext" {print $$1}')
UIMAGE_ENTRYADDR = $(shell $(NM) vmlinux | awk '$$NF == "_start" {print $$1}')
UIMAGE_COMPRESSION = gzip

OBJCOPYFLAGS_vmlinux.bin` <- `= -O binary`; `targets += vmlinux.bin vmlinux.gz vmImage

$(obj)/vmlinux.bin` <- `vmlinux FORCE`; `$(obj)/vmlinux.gz` <- `$(obj)/vmlinux.bin FORCE`; `$(obj)/vmImage` <- `$(obj)/vmlinux.gz FORCE`.

## Dependencies
- Dependencies are mostly implicit in the source form and build placement of this file.

## Integration Points
- Build integration: `targets` attaches `vmlinux.bin vmlinux.gz vmImage` to the active build graph.

## Risks
- Small metadata mistakes here can remove whole objects from the build or select incompatible feature combinations without obvious local errors.

## Test/Build Signals
- Build participation is explicit through `targets`.
- Build wiring is visible in the file itself, which makes `make` graph regressions easier to spot than pure runtime-only defects.
