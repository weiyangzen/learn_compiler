# Research: sources/linux/arch/arm64/include/asm/kasan.h

## Purpose
Provides the arm64 KASAN architecture hooks, especially tag manipulation helpers and init declarations for generic or software-tagged KASAN modes.

## Important APIs/Data Structures
- Functions and entry points: `kasan_init`, `kasan_early_init`.
- Important macros/constants: `__ASM_KASAN_H`, `arch_kasan_set_tag`, `arch_kasan_reset_tag`, `arch_kasan_get_tag`.

## Control Flow
The header is mostly compile-time branching: tag setters/getters always map to the architecture tag helpers, while init entry points are declared only for supported KASAN modes and otherwise reduced to stubs.

## Dependencies
- Direct header dependencies: `<linux/linkage.h>`, `<asm/memory.h>`, `<asm/mte-kasan.h>`, `<asm/pgtable-types.h>`.
- Configuration gates visible in this file: `CONFIG_KASAN_GENERIC`, `CONFIG_KASAN_SW_TAGS`.
- Supports assembly-specific inclusion paths, so callers must include it from the correct language context.

## Integration Points
Connects KASAN core code to arm64 tagging, MTE/KASAN support, and early initialization.

## Risks
Tagging hooks are central to memory-safety instrumentation. Wrong definitions can undermine KASAN without obvious build failures.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target. Configuration gating is visible through `CONFIG_KASAN_GENERIC`, `CONFIG_KASAN_SW_TAGS`, so meaningful coverage depends on building the relevant arm64 configurations. It has split C/assembly inclusion paths, so one common failure mode is using it from the wrong compilation context.
