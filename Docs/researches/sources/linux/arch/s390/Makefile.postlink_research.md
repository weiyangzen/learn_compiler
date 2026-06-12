# Research: sources/linux/arch/s390/Makefile.postlink

## Purpose
This postlink Makefile performs the extra s390 step of extracting relocations from `vmlinux` into a generated assembly file used by the boot code.

## Important APIs/Data Structures
The key variables are `CMD_RELOCS`, `OUT_RELOCS`, and the generated file `arch/s390/boot/relocs.S`.

## Control Flow
When the `vmlinux.unstripped` postlink target runs, the file creates the boot output directory and pipes the architecture relocation tool’s output into `arch/s390/boot/relocs.S`. The `clean` target deletes that generated file.

## Dependencies
It depends on `arch/s390/tools/relocs`, `vmlinux.unstripped`, and standard Kbuild include logic.

## Integration Points
This is the bridge between final-kernel linking and the boot image pipeline in `arch/s390/boot/Makefile`, which explicitly expects `relocs.S` to appear as a postlink artifact.

## Risks
If the postlink step is skipped or the relocation tool emits unexpected content, boot-time relocation handling in the decompressor/boot code will be wrong even though `vmlinux` itself linked successfully.

## Test/Build Signals
The existence and freshness of `arch/s390/boot/relocs.S` are the main signals. Build failures here surface as missing relocation data for subsequent boot-image objects.
