# Research: sources/linux/include/linux/compiler-gcc.h

## Purpose
Defines GCC-specific compiler feature glue for the common kernel compiler abstraction. It normalizes GCC version checks, relocation hiding, sanitizer opt-outs, diagnostics pragmas, and plugin-provided attributes.

## Important APIs/Data Structures
Important macros include `GCC_VERSION`, `RELOC_HIDE()`, `__latent_entropy`, `barrier_before_unreachable()`, `KASAN_ABI_VERSION`, `__noscs`, `__no_sanitize_address`, `__no_sanitize_thread`, `__no_sanitize_undefined`, `__no_sanitize_coverage`, `__no_sanitize_memory`, `__no_kmsan_checks`, `__diag_GCC*`, `__diag_ignore_all()`, and `CC_HAS_TYPEOF_UNQUAL`.

## Control Flow
There is no runtime flow. The preprocessor selects definitions based on GCC major/minor/patch version, sanitizer macros, GCC plugin flags, and kernel config symbols.

## Dependencies
This file must be included only after `compiler_types.h` sets up common attribute names and guards. It depends on GCC predefined macros, optional plugin macros such as `LATENT_ENTROPY_PLUGIN`, and config symbols including `CONFIG_ARCH_USE_BUILTIN_BSWAP`, `CONFIG_SHADOW_CALL_STACK`, and `CONFIG_KCOV`.

## Integration Points
The definitions feed the generic compiler layer and all architecture/kernel code that uses sanitizer suppression, branch barriers, relocation hiding, diagnostic suppression, or plugin annotations.

## Risks
Version thresholds are brittle: a compiler backport or regression can make a feature check wrong. Sanitizer opt-out attributes must prevent instrumentation in noinstr and low-level code. `RELOC_HIDE()` affects optimizer assumptions around pointer arithmetic and can change generated code in subtle memory-layout paths.

## Test/Build Signals
GCC builds across supported versions with KASAN, KCSAN/KCOV, shadow call stack where applicable, GCC plugins, and `CONFIG_ARCH_USE_BUILTIN_BSWAP` are the best coverage. Build warnings around unknown attributes or diagnostic pragmas indicate drift.
