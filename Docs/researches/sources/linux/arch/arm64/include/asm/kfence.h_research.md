# Research: sources/linux/arch/arm64/include/asm/kfence.h

## Purpose
Provides the small arm64 KFENCE arch glue needed to guard and unguard direct-mapped pages by toggling their validity and to report when direct-map manipulation is safe.

## Important APIs/Data Structures
The main interfaces are `kfence_protect_page()`, `arm64_kfence_can_set_direct_map()`, the `kfence_early_init` flag, and `arch_kfence_init_pool()` when KFENCE is enabled.

## Control Flow
Control flow is minimal: `kfence_protect_page()` flips the direct-map PTE validity via `set_memory_valid()` and always reports success, while `arm64_kfence_can_set_direct_map()` blocks direct-map changes during early KFENCE initialization so the allocator and mappings are not raced before setup is stable.

## Dependencies
Depends on `asm/set_memory.h` and optional `CONFIG_KFENCE` state. The real page-table and pool setup lives elsewhere; this header only exposes the arch-facing inline contract.

## Integration Points
Used by the generic KFENCE core whenever it needs to arm guard pages around the sampled allocation pool on arm64. The early-init flag ties this into the boot-time KFENCE initialization ordering.

## Risks
Because it manipulates mapping validity directly, any mismatch with the arm64 direct-map semantics can turn debugging instrumentation into real faults or leave guard pages ineffective. Returning unconditional success also assumes the lower layer cannot fail in a meaningful recoverable way.

## Test/Build Signals
Signals are successful `CONFIG_KFENCE` builds, pool initialization through `arch_kfence_init_pool()`, and runtime tests where out-of-bounds accesses hit invalid guard pages instead of silently succeeding.
