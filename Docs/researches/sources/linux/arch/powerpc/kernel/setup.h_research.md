# Research: sources/linux/arch/powerpc/kernel/setup.h

## Purpose
This header defines the shared setup-time interface between `setup-common.c` and the 32-bit/64-bit setup implementations. Its main job is to hide configuration-specific helpers behind a stable set of prototypes or no-op inline stubs.

## Important APIs/Data Structures
- Core prototypes: `initialize_cache_info()` and `irqstack_early_init()`.
- Conditional setup hooks: `setup_power_save()`, `check_smt_enabled()`, `setup_tlb_core_data()`, `exc_lvl_early_init()`, and `emergency_stack_init()`.
- PPC64-only declarations: `ppc64_bolted_size()` and `spr_default_dscr`.
- KVM and TAU helper declarations, with inline stubs when the relevant configs are off.

## Control Flow
- There is no runtime control flow in the header itself.
- The design pushes configuration choice to compile time: if a feature is disabled, callers still compile because they get a no-op inline function instead of needing local `#ifdef` logic.

## Dependencies
- PowerPC configuration macros such as `CONFIG_PPC32`, `CONFIG_PPC64`, `CONFIG_SMP`, `CONFIG_BOOKE`, and KVM/TAU feature flags.

## Integration Points
- `setup-common.c` includes this header and calls the declared helpers unconditionally.
- `setup_32.c` and `setup_64.c` provide the real implementations for the active architecture/configuration.
- Other PowerPC code can include this header for setup-time declarations such as `spr_default_dscr`.

## Risks
- The header is a compile-time contract: signature drift between declarations and implementations will surface late as build errors.
- Heavy use of conditional stubs can hide when a feature silently compiles out on a given configuration.

## Test/Build Signals
- No generated object code beyond inline stubs.
- The main signal is successful compilation across multiple PowerPC config combinations.
