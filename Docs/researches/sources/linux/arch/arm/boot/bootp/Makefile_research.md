# Research: sources/linux/arch/arm/boot/bootp/Makefile

## Purpose
This Makefile builds the `bootp` wrapper image that combines an ARM `zImage` with an appended initrd and a small assembly header that updates ATAG parameters before jumping into the kernel.

## Important APIs/data structures
- `PARAMS_PHYS` and `INITRD_PHYS` are derived from `PHYS_OFFSET` and optional architecture-specific `INITRD_OFFSET` defaults.
- `LDFLAGS_bootp` passes `initrd_phys` and `params_phys` as linker-defined symbols to the assembly sources.
- `AFLAGS_initrd.o := -DINITRD=\"$(INITRD)\"` tells `initrd.S` which external file to embed with `.incbin`.
- Primary build products are `bootp`, `init.o`, `kernel.o`, and `initrd.o`.

## Control flow
- The `initrd` phony target first validates that `PARAMS_PHYS`, `INITRD_PHYS`, and `INITRD` are all available.
- `kernel.o` embeds `arch/arm/boot/zImage`; `initrd.o` embeds the requested initrd file.
- The final `bootp` ELF is linked with `bootp.lds`, which picks up the assembly payload objects.

## Dependencies
- Depends on exported variables from `arch/arm/boot/Makefile`.
- Uses architecture-specific guessed `INITRD_OFFSET` defaults for a few legacy platforms.

## Integration points
- Works with `init.S`, `kernel.S`, and `initrd.S` to manufacture a self-contained boot image that can relocate the initrd and fix up the tag list before entering the real kernel.

## Risks
- The file explicitly notes that `PARAMS_PHYS` must remain within 4 MiB of `ZRELADDR` and that `INITRD_PHYS` must be in RAM; violating either assumption will produce a boot image that may fail very early.
- Dependencies on `.incbin` content are not tracked automatically, so the Makefile must force rebuilds for embedded binaries.

## Test/build signals
- Validation failures emit direct messages about missing `PHYS_OFFSET`, `PARAMS_PHYS`, `INITRD_OFFSET`, `INITRD_PHYS`, or `INITRD`.
- Successful output is the `bootp` image consumed by the higher-level `bootpImage` target.
