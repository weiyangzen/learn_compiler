# Research: sources/linux/arch/arm64/lib/Makefile

## Purpose
This makefile declares which low-level ARM64 library objects are built into the architecture support library and which ones are gated by configuration options.

## Important APIs/Data Structures
The main data structure is the Kbuild variable set: `lib-y` for always-linked library objects and `obj-*`/`lib-*` conditional lists for feature-gated objects. It pulls in core memory/string routines plus optional `uaccess_flushcache.o`, `error-inject.o`, `mte.o`, and `kasan_sw_tags.o`.

## Control Flow
Kbuild evaluates the unconditional `lib-y` list first, then appends optional objects when the corresponding `CONFIG_*` symbols are enabled. That means the assembly primitives and checksum/delay/insn helpers are baseline ARM64 library pieces, while MTE, software KASAN tagging, and error injection are modular capability extensions.

## Dependencies
Its dependencies are the object files in the same directory and Kconfig symbols such as `CONFIG_ARCH_HAS_UACCESS_FLUSHCACHE`, `CONFIG_FUNCTION_ERROR_INJECTION`, `CONFIG_ARM64_MTE`, and `CONFIG_KASAN_SW_TAGS`.

## Integration Points
This file is the build integration point for all reports under `sources/linux/arch/arm64/lib/`. Changes here decide whether exported symbols like `memcpy`, `__delay`, `__arch_copy_from_user`, or MTE tag helpers are present in the final ARM64 kernel image.

## Risks
The main risk is accidental omission or mis-gating of foundational objects, which can surface as unresolved symbols or silent fallback to generic implementations elsewhere. Feature-gated objects also need to stay aligned with their corresponding Kconfig and header contracts.

## Test/Build Signals
The primary signals are successful Kbuild evaluation and correct object inclusion in the ARM64 built-in archive. Config matrix builds that toggle MTE, KASAN SW tags, and function error injection are the most direct verification for this file.
