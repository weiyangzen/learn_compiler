# Research: sources/linux/include/linux/percpu.h

## Purpose
Declares the dynamic per-CPU allocator and boot-time first-chunk setup interfaces, plus size and reserve constants for per-CPU memory management.

## Important APIs/Data Structures
Constants define module reserve, minimum unit/allocation sizes, bitmap block sizing, and early/dynamic reserve sizes. `pcpu_group_info` describes CPU-to-unit groups, while `pcpu_alloc_info` describes static, reserved, dynamic, unit, atom, and allocation sizes for initial per-CPU layout. `enum pcpu_fc` selects automatic, embedded, or page-based first-chunk modes. Allocation APIs include `pcpu_alloc_noprof()`, `__alloc_percpu_gfp()`, `__alloc_percpu()`, `__alloc_reserved_percpu()`, `alloc_percpu*()`, `free_percpu()`, and `per_cpu_ptr_to_phys()`.

## Control Flow
During boot, architecture or generic setup builds a `pcpu_alloc_info`, chooses an embedding/page strategy, and calls first-chunk setup. Runtime callers allocate typed per-CPU objects through macros that pass size, alignment, reservation class, and GFP flags to `pcpu_alloc_noprof()`, then release with `free_percpu()`.

## Dependencies
Includes allocation tags, mm debug, preemption, SMP, PFN helpers, init, cleanup, scheduler, and `asm/percpu.h`.

## Integration Points
All dynamic per-CPU users, including per-CPU counters/refcounts and architecture setup code, use this allocator surface.

## Risks
Reserve sizing is architecture/configuration-sensitive. The allocator is used before slab is initialized, so boot ordering is delicate. Incorrect alignment or freeing non-per-CPU pointers can corrupt allocator metadata.

## Test/Build Signals
Boot tests across SMP/UP, module, random kmalloc cache, and first-chunk modes validate constants and setup. Runtime tests should allocate/free varied sizes and confirm `is_kernel_percpu_address()` and physical translation behavior.
