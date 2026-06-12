# Research: sources/linux/arch/arm/mm/proc-arm720.S

## Purpose
Supplies ARM710T and ARM720T processor support, including simple writethrough-cache MMU switching and paired `proc_info` records for both CPUs.

## Important APIs/Data Structures
- `cpu_arm720_*` hooks for runtime MM operations.
- Two setup entry points: `__arm710_setup` and `__arm720_setup`.
- `arm710_cr1_clear/set`, `arm720_crval`, and the `arm720_proc_info` macro-generated descriptors.
- `define_processor_functions arm720, dabort=v4t_late_abort, pabort=legacy_pabort`.

## Control Flow
- `cpu_arm720_switch_mm()` invalidates cache, loads the new page-table pointer, and flushes the TLB when MMU support is enabled.
- `cpu_arm720_set_pte_ext()` uses `armv3_set_pte_ext` with writethrough-specific handling (`wc_disable=0`).
- Setup paths invalidate caches/TLBs, then combine the per-core control masks into the boot control register.
- `arm720_proc_info` emits one descriptor for ARM710T and one for ARM720T, each pointing at the right setup function.

## Dependencies
- `proc-macros.S` for PTE programming and processor-function table generation.
- Old v4 helper tables such as `v4_tlb_fns`, `v4wt_user_fns`, and `v4_cache_fns`.

## Integration Points
- CPU matching is split across two IDs but both share the same runtime processor function table.
- The file is wired into the late-abort path rather than the early-abort handlers used by several newer cores.

## Risks
- The implementation assumes the ARM720 writethrough IDC cache model; using it on a different cache behavior would invalidate the minimal cleaning strategy.
- Shared runtime hooks for ARM710T and ARM720T mean setup differences must be handled entirely in the setup descriptors.

## Test/Build Signals
- Build-time signal is successful emission of both `proc_info` blocks.
- Runtime signal is correct CPU match and stable address-space switching on ARM710T/ARM720T class systems.
