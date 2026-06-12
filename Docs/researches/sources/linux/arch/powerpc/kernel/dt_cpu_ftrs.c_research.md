# Research: sources/linux/arch/powerpc/kernel/dt_cpu_ftrs.c

## Purpose
Builds the active CPU feature model from an `ibm,powerpc-cpu-features` device-tree description instead of a fixed PVR table, enabling dynamic setup of ISA level, MMU mode, facility bits, PMU state, and CPU quirks.

## Important APIs/data structures
- `struct dt_cpu_feature`: parsed representation of one DT feature node, including enable/disable state and privilege/support bit metadata.
- `base_cpu_spec`: seed `struct cpu_spec` used when DT mode is active.
- Core entrypoints: `dt_cpu_ftrs_init(void *fdt)`, `dt_cpu_ftrs_scan()`, and `dt_cpu_ftrs_in_use()`.
- Setup/enable helpers such as `cpufeatures_setup_cpu()`, `cpufeatures_setup_start()`, `cpufeatures_process_feature()`, `cpufeatures_deps_enable()`, `cpufeatures_setup_finished()`, and many `feat_enable_*()` special cases.
- Saved register block `system_registers` and restore hook `__restore_cpu_cpufeatures()`.

## Control flow
- `dt_cpu_ftrs_init()` verifies the FDT, searches for a compatible CPU-features node, honors `dt_cpu_ftrs=off`, seeds `base_cpu_spec`, and marks DT mode active.
- `dt_cpu_ftrs_scan()` later walks the compatible node, allocates an array of `dt_cpu_feature` records, applies ISA-level defaults, processes independent features first, then recursively resolves dependency-linked features.
- Known features are dispatched through `dt_cpu_feature_match_table`; unknown features can be enabled opportunistically unless `dt_cpu_ftrs=known` disables that path.
- Special enable handlers program LPCR, HFSCR, FSCR, PCR, PMU registers, and user-visible HWCAP bits while also selecting platform machine-check handlers and PMU metadata.
- Finalization applies CPU quirks derived from PVR, snapshots the resulting LPCR/HFSCR/FSCR/PCR values for future restore, and publishes `powerpc_base_platform`.

## Dependencies
- Depends on FDT parsing, memblock allocation, jump-label/feature infrastructure, `struct cpu_spec`, machine-check entrypoints, MMU feature macros, and many PowerPC SPR definitions.

## Integration points
- Provides an alternate path to `cputable.c` PVR-table identification by directly calling `set_cur_cpu_spec()` with `base_cpu_spec`.
- Supplies `cpu_restore = __restore_cpu_cpufeatures`, so secondary CPUs and restore paths replay DT-selected register state.
- Influences user ABI via `cpu_user_features/cpu_user_features2` HWCAP bits and kernel behavior via `cur_cpu_spec->cpu_features/mmu_features`.

## Risks
- The file mixes DT-described features with hard-coded quirk repair; divergence between firmware descriptions and kernel expectations can mis-advertise facilities.
- Dependency resolution is recursive and stateful; malformed phandle dependencies can silently disable feature chains.
- Several enable hooks intentionally suppress FSCR exposure or patch around errata, so “simplifying” them would break lazy facility handling or CPU bug workarounds.

## Test/build signals
- Build signals include successful early-param registration and linkage of all referenced machine-check and PMU helpers.
- Runtime signals are boot logs like `dt-cpu-ftrs: setup for ISA ...`, correct final feature bitmasks, accurate HWCAP exposure, and working radix/hash/PMU facilities on DT-described systems.
