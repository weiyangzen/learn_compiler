# Research: sources/linux/arch/csky/mm/init.c

## Purpose
This implementation file provides the init.c architecture-specific runtime logic for sources/linux/arch/csky/mm. The visible entry points center on `EXPORT_SYMBOL`, `free_initmem`, `pgd_init`, `mmu_init`, and `fixrange_init` and the file uses local macros such as `PTRS_KERN_TABLE` to translate Linux core hooks into target-specific behavior.

## Important APIs/Data Structures
Primary callable surface: `EXPORT_SYMBOL`, `free_initmem`, `pgd_init`, `mmu_init`, `fixrange_init`, and `fixaddr_init`. Important constants/macros: `PTRS_KERN_TABLE`. Direct dependencies exposed in the file include `linux/bug.h`, `linux/module.h`, `linux/init.h`, `linux/signal.h`, `linux/sched.h`, `linux/kernel.h`, `linux/errno.h`, `linux/string.h`, `linux/types.h`, and `linux/pagemap.h`.

## Control Flow
Control flow is organized around helper-to-entry-point progression: file-local logic prepares architecture state, then externally reachable routines such as `EXPORT_SYMBOL`, `free_initmem`, `pgd_init`, `mmu_init`, and `fixrange_init` validate inputs, invoke lower-level kernel primitives, and finish by updating CPU, tracing, or MM-visible state.

## Dependencies
Header-level dependencies: `linux/bug.h`, `linux/module.h`, `linux/init.h`, `linux/signal.h`, `linux/sched.h`, `linux/kernel.h`, `linux/errno.h`, `linux/string.h`, `linux/types.h`, `linux/pagemap.h`, `linux/ptrace.h`, and `linux/mman.h`.

## Integration Points
`sources/linux/arch/csky/mm/init.c` integrates upward with generic kernel subsystems through exported routines such as `EXPORT_SYMBOL`, `free_initmem`, `pgd_init`, `mmu_init`, `fixrange_init`, and `fixaddr_init` and downward with architecture support from `linux/bug.h`, `linux/module.h`, `linux/init.h`, `linux/signal.h`, `linux/sched.h`, and `linux/kernel.h`. It is typically selected when the `sources/linux/arch/csky/mm` subtree is enabled.

## Risks
Architecture code is sensitive to ABI, register, cache, and memory-ordering assumptions; small logic changes can fail only on real hardware or SMP paths.

## Test/Build Signals
Build health is signaled first by successful architecture compilation with the relevant config options enabled. Runtime confidence comes from subsystem-specific kernel selftests, boot smoke tests, and architecture exercisers for the touched area.
