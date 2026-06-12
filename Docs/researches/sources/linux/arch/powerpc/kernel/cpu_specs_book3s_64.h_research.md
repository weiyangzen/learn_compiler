# Research: sources/linux/arch/powerpc/kernel/cpu_specs_book3s_64.h

## Purpose
Defines the 64-bit Book3S `cpu_specs[]` table for PPC970, POWER5 through POWER11, Cell, and PA6T systems, including user capability exposure, MMU traits, PMU metadata, and setup/restore callbacks.

## Important APIs/data structures
- `static struct cpu_spec cpu_specs[] __initdata`.
- Common capability macros such as `COMMON_USER_POWER7`, `COMMON_USER2_POWER8`, `COMMON_USER2_POWER10`, and related aliases.
- Entries populate `cpu_setup`, `cpu_restore`, `machine_check_early`, `num_pmcs`, `pmc_type`, `platform`, and generation-specific feature flags.

## Control flow
- `identify_cpu()` scans this ordered table to match either architected or raw PVR encodings.
- For POWER7+ generations, the chosen entry wires in setup/restore functions from `cpu_setup_power.c`.
- The top-of-file note documents an important asymmetry: on ppc64 only the boot CPU runs `cpu_setup()`, while later state propagation depends on restore/save paths.

## Dependencies
- Depends on `struct cpu_spec`, Book3S 64 feature/MMU macros, machine-check realmode entrypoints, and setup/restore symbols such as `__setup_cpu_ppc970`, `__setup_cpu_power8`, and `__restore_cpu_power10`.

## Integration points
- Included via `cpu_specs.h` when `CONFIG_PPC_BOOK3S_64` is enabled.
- Central to `cputable.c` CPU identification and to all later feature gating, PMU selection, and early machine-check handling.

## Risks
- Raw vs architected PVR entries must be kept consistent; otherwise compatibility modes can lose PMU metadata or errata flags.
- The explicit note about boot-CPU-only setup indicates restore paths are critical; stale restore hooks would break secondary CPUs or suspend/resume.

## Test/build signals
- Build signal is successful linkage of all referenced setup/restore/machine-check symbols for 64-bit Book3S kernels.
- Runtime signals include correct POWER generation naming, user HWCAP exposure, PMU counter counts, and successful secondary CPU bringup.
