# Research: sources/linux/arch/s390/include/asm/kfence.h

## Purpose
Provides the s390 KFENCE hooks for preparing the guardable pool and toggling page protection around KFENCE objects.

## Important APIs/data structures
Key interfaces are `arch_kfence_init_pool()`, `arch_kfence_test_address()`, `kfence_protect_page()`, and the external helper `__kernel_map_pages()`.

## Control flow
Initialization optionally converts the KFENCE pool to 4K mappings via `set_memory_4k()`. Protection changes then call `__kernel_map_pages()` on the relevant page with the inverse of the requested `protect` state.

## Dependencies
Depends on generic KFENCE/MM headers plus `asm/set_memory.h` and `asm/page.h`. Behavior is gated by `CONFIG_KFENCE`.

## Integration points
Used directly by the generic KFENCE core whenever it initializes the pool or flips a page between accessible and protected states.

## Risks
KFENCE relies on page-granular mapping behavior; if s390 mapping granularity or `__kernel_map_pages()` semantics diverge, guard pages stop behaving like faults. The 4K remap step is especially important because larger mappings would undermine protection boundaries.

## Test/build signals
Signals are successful KFENCE-enabled boot and the ability to trigger expected guard-page faults in KFENCE tests. This header alone does not enforce those semantics.
