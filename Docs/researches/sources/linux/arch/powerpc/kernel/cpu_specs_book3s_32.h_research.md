# Research: sources/linux/arch/powerpc/kernel/cpu_specs_book3s_32.h

## Purpose
Defines the 32-bit Book3S `cpu_specs[]` table for classic 6xx/7xx/74xx/e300-class processors, associating PVR ranges with feature flags, MMU traits, PMU metadata, and setup handlers.

## Important APIs/data structures
- `static struct cpu_spec cpu_specs[] __initdata` with many ordered entries for 603, 82xx, G2/e300, 604, 7xx, and G4 families plus a generic fallback.
- Important fields include `cpu_features`, `mmu_features`, `num_pmcs`, `pmc_type`, `cpu_setup`, `machine_check`, and `platform`.
- Setup hooks include `__setup_cpu_603`, `__setup_cpu_604`, `__setup_cpu_750`, `__setup_cpu_750cx`, `__setup_cpu_750fx`, `__setup_cpu_7400`, `__setup_cpu_7410`, and `__setup_cpu_745x`.

## Control flow
- `identify_cpu()` scans the table in order and selects the first matching masked PVR.
- The table uses progressively broader matches so stepping- or family-specific entries win before generic ones.
- PMU metadata is embedded per CPU family and later consumed by performance-monitor code through `cur_cpu_spec`.

## Dependencies
- Relies on classic Book3S feature/MMU macros and multiple machine-check handlers such as `machine_check_generic` and `machine_check_83xx`.
- Depends on Kconfig guards like `CONFIG_PPC_BOOK3S_603` and `CONFIG_PPC_83xx`.

## Integration points
- Included by `cpu_specs.h` for `CONFIG_PPC_BOOK3S_32`.
- Drives early setup in `cputable.c` and informs assembly feature fixups, MMU behavior, and user-visible hardware capability bits.

## Risks
- This table is large and order-sensitive; overlapping masks can easily cause the wrong CPU family to be selected.
- PMU, BAT, and DTLB-LRU flags are behavioral contracts for low-level code, so table drift can create hard-to-debug runtime breakage.

## Test/build signals
- Build signal is successful resolution of all referenced setup handlers for the enabled 32-bit subfamilies.
- Runtime signals include correct `/proc/cpuinfo` naming, PMU counter count/type, and expected MMU behavior on each Book3S 32-bit platform.
