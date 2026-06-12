# Research: sources/linux/arch/arm/mach-pxa/Makefile

## Purpose
- Build manifest for `mach-pxa`. It determines the core objects always linked for PXA and the extra SoC- or board-specific translation units selected by Kconfig symbols.

## Important APIs/Data Structures
- The file is mostly declarative; the important surface is its macro set and the exported declarations that other machine files compile against.

## Control Flow
- The file unconditionally links the shared core objects first, then appends family-specific objects under `CONFIG_PXA25x`, `CONFIG_PXA27x`, and `CONFIG_PXA3xx`, plus optional legacy board files such as Gumstix and its EPD expansions.

## Dependencies
- The file has no meaningful local include graph beyond the standard kernel build environment.

## Integration Points
- The integration surface is primarily compile-time: other machine sources include this file's declarations and macros to stay in sync.

## Risks
- The main risk is maintenance drift in old machine code that depends on compile-time constants more than runtime discovery.

## Test/Build Signals
- Build signal is object selection: the right `obj-$(CONFIG_...)` lines must pull in the SoC support files, MFP implementation, and optional legacy boards for the chosen configuration.
