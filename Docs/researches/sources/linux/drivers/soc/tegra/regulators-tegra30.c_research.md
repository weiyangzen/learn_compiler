# Research: sources/linux/drivers/soc/tegra/regulators-tegra30.c

## Purpose

This file implements the Tegra30 regulator coupler for CPU and CORE rails. It enforces Tegra30 voltage spread rules, keeps CORE high enough for CPU voltage, preserves safe boot levels until PMC state sync, and prepares rails for suspend and reboot.

## Important APIs/data structures

- `struct tegra_regulator_coupler`: stores the regulator coupler callbacks, attached core/cpu regulator devices, notifier blocks, boot voltage floors, and mode flags.
- `tegra30_voltage_update()`: central balancing algorithm for CPU and CORE rails.
- `tegra30_core_limit()`: clamps CORE minimum until `tegra_pmc_core_domain_state_synced()` allows full scaling.
- `tegra30_core_cpu_limit()`: maps CPU voltage bands to required minimum CORE voltage, with speedo-ID-specific behavior.
- `tegra30_cpu_nominal_uV()` and `tegra30_core_nominal_uV()`: choose suspend nominal voltages from `tegra_sku_info`.
- `tegra30_regulator_balance_voltage()`: regulator framework callback for coupled rail balancing.

## Control flow

At `arch_initcall`, registration occurs only for `"nvidia,tegra30"` machines. Regulators attach when their OF nodes advertise core or CPU role properties. On balance requests, the coupler samples reboot/suspend mode flags and invokes `tegra30_voltage_update()`.

The update path gathers max-spread and max-step constraints, applies fallbacks when DT omits them, clamps CORE minimum until PMC sync, checks consumer constraints, stores the CPU boot voltage, preserves CPU voltage if there are no consumers, optionally restores reboot or suspend nominal targets, fixes any existing CORE/CPU violation, then iterates CPU and CORE voltages in safe steps until both rails reach their targets.

Suspend and reboot notifiers request mode-specific voltage synchronization by calling `regulator_sync_voltage_rdev()` on CPU and CORE rails.

## Dependencies

The file depends on regulator coupler APIs, reboot/PM notifiers, OF machine matching and regulator role properties, Tegra fuse speedo IDs, and PMC core-domain sync state.

## Integration points

Device-tree regulator nodes identify rails with `nvidia,tegra-core-regulator` and `nvidia,tegra-cpu-regulator`. Fuse-derived `cpu_speedo_id` and `soc_speedo_id` influence nominal suspend voltages and CORE requirements. PMC genpd/OPP sync controls when the initial CORE clamp can be lifted.

## Risks

Fallback max-spread/max-step values allow operation with incomplete DT constraints but may be wrong for a board. `tegra30_core_cpu_limit()` returns `-EINVAL` above its supported CPU voltage range, so high-voltage requests can fail. The iterative sequencing assumes regulator set operations reach requested targets exactly. Unknown speedo IDs fall into default nominal voltage cases that may be conservative but not optimal.

## Test/build signals

Build coverage requires Tegra30 and regulator coupler support. Runtime signals include successful coupler registration, no missing role-property attachment failures for intended regulators, `core voltage initialized` and `voltage state synced` logs, absence of core voltage constraint errors, and reliable suspend/resume/reboot voltage synchronization.
