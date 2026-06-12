# Research: sources/linux/arch/loongarch/Kconfig

## Purpose
This file is the main LoongArch architecture configuration definition. It declares the architecture entry symbol, selects generic kernel capabilities, exposes machine variants and CPU feature toggles, and controls many build-time policies for the LoongArch port.

## Important APIs/Data Structures
Important configuration blocks include `config LOONGARCH`, word-size options like `32BIT` and `64BIT`, machine selections such as `MACH_LOONGSON32` and `MACH_LOONGSON64`, and feature probes driven by assembler/compiler capability expressions like `as-instr(...)` and `cc-option(...)`. It also exposes kernel-policy toggles around caches, KASLR, ioremap modes, vector features, hypervisor support, and maximum CPU count.

## Control Flow
Kconfig dependency flow determines which symbols become visible or selected based on the chosen machine family, compiler support, and architecture bitness. This file therefore governs which code paths the LoongArch Makefiles and headers are allowed to assume at build time.

## Dependencies
It depends on the Kconfig language, compiler feature tests, and many generic kernel config symbols. The architecture Makefile and headers such as `asm/atomic.h`, `asm/asm.h`, and `asm/acpi.h` all rely on symbols defined here.

## Integration Points
This file feeds every other LoongArch build artifact in the listed subset: `Makefile`, `Kconfig.debug`, crypto build gating, and feature-sensitive headers like `atomic.h`, `asmmacro.h`, and `acpi.h`. Its selected symbols also align with assembly feature patching described by the alternative-instruction headers.

## Risks
Because the file is large and central, a bad dependency or incorrect compiler capability probe can make the architecture appear to support instructions or facilities that the toolchain or hardware cannot actually provide. That kind of drift typically causes late build failures or runtime illegal-instruction faults.

## Test/Build Signals
The strongest signal is successful configuration and compilation across representative LoongArch defconfigs. Feature-specific validation requires builds or boots with options like AMO, ACPI, KASLR, vector extensions, and KVM enabled where supported.
