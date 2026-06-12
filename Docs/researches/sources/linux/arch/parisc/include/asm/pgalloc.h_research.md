# Research: sources/linux/arch/parisc/include/asm/pgalloc.h

## Purpose
Architecture header that defines PARISC page-table allocation helpers for PGD/PMD/PUD levels.

## Important APIs/Data Structures
Named structures: `struct ptdesc`. Defined inline/local routines: `pgd_alloc`, `pud_populate`, `pmd_alloc_one`, `pmd_populate_kernel`. Important macros/constants: `pmd_populate`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers. The visible feature split is controlled by `CONFIG_PGTABLE_LEVELS`.

## Dependencies
Direct include dependencies: `linux/gfp.h`, `linux/mm.h`, `linux/threads.h`, `asm/processor.h`, `asm/fixmap.h`, `asm/cache.h`, `asm-generic/pgalloc.h`. Behavior/layout depends on config guards such as `CONFIG_PGTABLE_LEVELS`.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Structure and typedef definitions are ABI- or layout-sensitive for any assembly, firmware, or userspace-facing code that consumes them. Inline assembly and memory-order assumptions must stay consistent with the hardware model and compiler behavior. Configuration splits under `CONFIG_PGTABLE_LEVELS` need coverage because one variant can rot while another remains buildable.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
