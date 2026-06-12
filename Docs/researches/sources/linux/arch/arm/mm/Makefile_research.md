# Research: sources/linux/arch/arm/mm/Makefile

## Purpose
This Makefile is the build-time dispatcher for ARM MM support sources. It decides which abort handlers, cache backends, TLB helpers, copy-page implementations, and outer-cache controllers become part of the kernel image.

## Important APIs/Data Structures
Its core interface is the `obj-y` and `obj-$(CONFIG_...)` lists. Important groupings are the abort objects (`abort-*.o`), cache backends (`cache-v4.o`, `cache-v7.o`, `cache-fa.o`, `cache-v7m.o`), outer-cache controllers (`cache-l2x0.o`, `cache-b15-rac.o`, `cache-uniphier.o`), and special flags such as `KASAN_SANITIZE_mmu.o := n`.

## Control Flow
The file first adds common MM objects, then splits MMU versus NOMMU/MPU support, then conditionally appends debug helpers, alignment handling, abort models, cache models, copy-page models, TLB models, CPU-specific proc files, and outer-cache controllers. The object choice is entirely driven by the Kconfig symbols defined in `Kconfig`.

## Dependencies
It depends on the kernel kbuild system and on configuration symbols such as `CONFIG_CPU_ABRT_EV6`, `CONFIG_CPU_CACHE_V7`, `CONFIG_CACHE_L2X0`, and `CONFIG_ALIGNMENT_TRAP`. It also implicitly depends on the corresponding sources exporting the symbols expected by the common ARM MM code.

## Integration Points
This is the bridge between the configuration layer and the implementation files covered by the rest of this work item. For example, selecting `CONFIG_CPU_ABRT_EV4T` pulls in `abort-ev4t.o`, and selecting `CONFIG_CACHE_L2X0_PMU` pulls in `cache-l2x0-pmu.o`.

## Risks
The main risk is configuration skew: a symbol may select a backend that is incompatible with the chosen CPU or with another MM component. The Makefile also encodes important negative choices, such as skipping KASAN instrumentation for certain low-level files, so accidental edits can break boot-critical paths.

## Test/Build Signals
The strongest signal is the object list in a configured build tree: the expected `.o` files should appear for the target CPU/cache combination. Link-time failures or duplicate/undefined low-level cache symbols are likely indicators that the Makefile and Kconfig logic diverged.
