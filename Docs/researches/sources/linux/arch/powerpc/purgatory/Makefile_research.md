# Research: sources/linux/arch/powerpc/purgatory/Makefile

## Purpose
Defines how the PowerPC kexec purgatory payload is built and wrapped for inclusion in the kernel image.

## Important APIs/Data Structures
The make rules produce `trampoline_$(BITS).o`, link it into `purgatory.ro` with `purgatory_start` as the entry symbol, then make `kexec-purgatory.o` depend on the resulting relocatable blob. It also strips profile-guided optimization flags from `KBUILD_CFLAGS` because overlapping text sections break kexec purgatory linking.

## Control Flow
The build first compiles the architecture-specific trampoline source, links it into `purgatory.ro` using `ld -r --no-undefined`, and then packages that binary into `kexec-purgatory.o` through an `.incbin` wrapper. The target list ensures the objects participate in the architecture build.

## Dependencies
Depends on Kbuild variables such as `BITS`, `KBUILD_CFLAGS`, `LDFLAGS_purgatory.ro`, and the assembly sources in the same directory.

## Integration Points
Feeds the kexec subsystem: `kexec-purgatory.S` embeds the linked binary, and higher-level PowerPC kexec code can reference the exported binary and size symbols.

## Risks
The comment documents a concrete build hazard with LLVM PGO; reintroducing `-fprofile-*` flags can generate invalid overlapping text sections. The `--no-undefined` linker flag also means any new trampoline symbol dependency must be resolved inside purgatory.

## Test/Build Signals
Successful generation of `purgatory.ro` and `kexec-purgatory.o` is the direct build signal. Link-time undefined-symbol failures or overlapping-section errors are the expected failure mode if the rules or flags are wrong.
