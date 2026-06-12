# Research: sources/linux/arch/csky/mm/tcm.c

## Purpose
This implementation file provides the tcm.c architecture-specific runtime logic for sources/linux/arch/csky/mm. The visible entry points center on `tcm_mapping_init`, `EXPORT_SYMBOL`, `tcm_free`, `EXPORT_SYMBOL`, and `tcm_setup_pool` and the file uses local macros such as architecture encodings to translate Linux core hooks into target-specific behavior.

## Important APIs/Data Structures
Primary callable surface: `tcm_mapping_init`, `EXPORT_SYMBOL`, `tcm_free`, `tcm_setup_pool`, `tcm_init`, and `arch_initcall`. Important types or declarations: `struct gen_pool`. Direct dependencies exposed in the file include `linux/highmem.h`, `linux/genalloc.h`, `asm/tlbflush.h`, and `asm/fixmap.h`.

## Control Flow
Control flow is organized around helper-to-entry-point progression: file-local logic prepares architecture state, then externally reachable routines such as `tcm_mapping_init`, `EXPORT_SYMBOL`, `tcm_free`, `tcm_setup_pool`, and `tcm_init` validate inputs, invoke lower-level kernel primitives, and finish by updating CPU, tracing, or MM-visible state.

## Dependencies
Header-level dependencies: `linux/highmem.h`, `linux/genalloc.h`, `asm/tlbflush.h`, and `asm/fixmap.h`. Conditional behavior is gated by `CONFIG_DTCM_NR_PAGES`, `CONFIG_DTCM_RAM_BASE`, `CONFIG_HAVE_DTCM`, `CONFIG_ITCM_NR_PAGES`, and `CONFIG_ITCM_RAM_BASE`.

## Integration Points
`sources/linux/arch/csky/mm/tcm.c` integrates upward with generic kernel subsystems through exported routines such as `tcm_mapping_init`, `EXPORT_SYMBOL`, `tcm_free`, `tcm_setup_pool`, `tcm_init`, and `arch_initcall` and downward with architecture support from `linux/highmem.h`, `linux/genalloc.h`, `asm/tlbflush.h`, and `asm/fixmap.h`. It is typically selected when the `sources/linux/arch/csky/mm` subtree is enabled.

## Risks
Architecture code is sensitive to ABI, register, cache, and memory-ordering assumptions; small logic changes can fail only on real hardware or SMP paths. Conditional compilation via `CONFIG_DTCM_NR_PAGES`, `CONFIG_DTCM_RAM_BASE`, `CONFIG_HAVE_DTCM`, and `CONFIG_ITCM_NR_PAGES` can hide build or runtime regressions in less common configurations.

## Test/Build Signals
Build health is signaled first by successful architecture compilation with the relevant config options enabled. Important coverage should include configurations gated by `CONFIG_DTCM_NR_PAGES`, `CONFIG_DTCM_RAM_BASE`, `CONFIG_HAVE_DTCM`, `CONFIG_ITCM_NR_PAGES`, and `CONFIG_ITCM_RAM_BASE`.
