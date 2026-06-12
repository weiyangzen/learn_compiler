# Research: sources/linux/arch/arm64/mm/Makefile

## Purpose
This makefile defines the ARM64 MM object set and the configuration gates for optional memory-management features such as contiguous PTEs, MTE swap support, and guarded control stacks.

## Important APIs/Data Structures
The key data is the Kbuild object lists: base `obj-y` objects, conditional `obj-*` extensions, and KASAN-sanitizer overrides for specific objects. In this subset it includes `dma-mapping.o`, `extable.o`, `fault.o`, `cache.o`, `copypage.o`, `flush.o`, `context.o`, `fixmap.o`, and conditionally `contpte.o` and `gcs.o`.

## Control Flow
Kbuild always includes the base MM objects, then appends optional feature objects when matching configuration symbols are enabled. The sanitizer overrides explicitly disable KASAN for selected low-level MM objects where instrumentation would be inappropriate or too fragile.

## Dependencies
Dependencies are the objects named in this file and Kconfig symbols like `CONFIG_ARM64_CONTPTE`, `CONFIG_ARM64_GCS`, `CONFIG_ARM64_MTE`, `CONFIG_KASAN`, and debug-related toggles.

## Integration Points
This file is the build switchboard for the source files in `sources/linux/arch/arm64/mm/`. It determines whether runtime pieces like contiguous-PTE support or guarded control stack syscalls are present in the built kernel.

## Risks
Mis-gating a core MM object would cause immediate link or boot failures, while mis-gating optional objects can produce feature mismatches that only appear under specific configs. Sanitizer annotations are also sensitive because these files often manipulate raw page tables and exception state.

## Test/Build Signals
The main signals are successful ARM64 MM builds across config matrices, especially with `CONFIG_ARM64_CONTPTE`, `CONFIG_ARM64_GCS`, and `CONFIG_KASAN` toggled on and off.
