# Research: sources/linux/arch/powerpc/kernel/misc_32.S

## Purpose
Holds PPC32-specific assembly utilities that do not belong in the shared `misc.S`, including GOT relocation, CPU setup invocation, CPU-frequency register tweaks, page copying, 64-bit arithmetic helper intrinsics, and secondary-CPU resume glue.

## Important APIs/Data Structures
Important symbols are `reloc_got2`, `call_setup_cpu`, `low_choose_750fx_pll`, `low_choose_7447a_dfs`, `copy_page`, `__ashrdi3`, `__ashldi3`, `__lshrdi3`, `__cmpdi2`, `__ucmpdi2`, `__bswapdi2`, and `start_secondary_resume`. The routines depend on CPU SPRs like HID0/HID1 and on ABI conventions for 64-bit values split across `r3/r4`.

## Control Flow
`reloc_got2` walks `.got2` and adds the runtime relocation delta to every entry. `call_setup_cpu` loads the relocated current CPU spec, fetches its setup callback, and branches to it if present. The cpufreq helpers temporarily clear `MSR_EE`, modify PLL or DFS bits in HID registers, and restore interrupt state. `copy_page` uses `dcbt` prefetch and `dcbz` zero-allocate loops to copy a full page a cacheline at a time. The arithmetic helpers provide compiler runtime support for shifts, comparisons, and byte-swaps, while `start_secondary_resume` rebuilds the secondary CPU stack and tail-calls into `start_secondary`.

## Dependencies
Depends on PPC32 MMU/cache macros, CPU table metadata, thread and task offsets, BUG/warn emission support, and SMP startup code. Some paths are gated by `CONFIG_CPU_FREQ_PMAC`, `CONFIG_PPC_BOOK3S_32`, and `CONFIG_SMP`.

## Integration Points
The file supports multiple subsystems: early relocation, CPU bring-up, PMAC frequency scaling, generic page copying, compiler-generated 64-bit helper calls, and SMP resume. Several functions are exported because generic kernel or compiler-generated code can reference them directly.

## Risks
Most helpers manipulate low-level CPU state directly, so wrong register sequences can break interrupt state, power management, or cache coherence. `copy_page` assumes cacheable, aligned destinations and emits a WARN when alignment is wrong, which is a clue that callers must satisfy strict preconditions. The arithmetic helpers are small but ABI-critical because compiler-generated code trusts their exact semantics.

## Test/Build Signals
Build signals are the configuration guards around PMAC frequency support and SMP startup. Runtime confirmation includes successful early relocation, working page copying, functional cpufreq transitions on supported PPC32 Macs, and successful secondary-CPU startup. Breakage tends to appear as boot hangs on secondary CPUs, bad page contents, or inexplicable arithmetic/runtime-link failures in 32-bit kernels.
