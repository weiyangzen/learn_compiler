# Research: sources/linux/drivers/hwmon/fam15h_power.c

## Purpose

`fam15h_power.c` is a PCI hwmon driver for AMD Family 15h/16h northbridge function 4 devices. It reports processor power limits, estimated instantaneous package power for selected Family 15h models, and accumulated compute-unit average power when the CPU advertises accumulated-power MSR support.

## Important APIs/data structures

- `struct fam15h_power_data` stores the backing PCI function, TDP scaling factors, exposed attribute groups, accumulated compute-unit power state, PTSC snapshots, online compute-unit markers, and the configurable averaging interval.
- PCI registers include `REG_PROCESSOR_TDP`, `REG_TDP_RUNNING_AVERAGE`, `REG_TDP_LIMIT3`, and `REG_NORTHBRIDGE_CAP`.
- MSRs `MSR_F15H_CU_PWR_ACCUMULATOR`, `MSR_F15H_PTSC`, and `MSR_F15H_CU_MAX_PWR_ACCUMULATOR` are used for compute-unit accumulated power.
- Sysfs attributes are `power1_crit`, conditionally `power1_input`, and conditionally `power1_average` plus `power1_average_interval`.
- `fam15h_power_init_attrs()` dynamically builds the hwmon attribute group according to CPU family/model and `X86_FEATURE_ACC_POWER`.

## Control flow

The PCI core matches supported AMD northbridge F4 device IDs. `fam15h_power_probe()` first calls `tweak_runavg_range()` for every node, because package counters can work together across nodes. It then filters out non-primary nodes with `should_load_on_this_node()`, allocates data, initializes power scaling in `fam15h_power_init_data()`, stores the PCI device pointer, and registers a devm hwmon device with dynamic groups.

`fam15h_power_init_data()` reads processor TDP and TDP-limit registers, computes `tdp_to_watts`, `base_tdp`, and `processor_pwr_watts`, builds attributes, and, if accumulated power is supported, reads the sample ratio from CPUID, reads the maximum accumulator MSR, sets the default average interval to 10 ms, and seeds initial compute-unit snapshots.

`power1_input_show()` reads D18F5 running-average and TDP-limit registers, applies Carrizo-or-later bitfield widths when needed, converts the fixed-point value to microwatts, and returns it. `power1_average_show()` reads per-compute-unit MSRs on representative online CPUs, sleeps for `power_period`, reads again, handles accumulator wrap, and computes average microwatts. `power1_average_interval_store()` allows 1 to 1000 ms.

Resume re-applies the running-average range quirk.

## Dependencies

- Linux PCI, hwmon, CPU topology, cpumask, CPU hotplug read locking, scheduler timeout, x86 CPUID/MSR helpers, and AMD northbridge PCI IDs.
- Requires CPU feature detection for `X86_FEATURE_ACC_POWER`.
- Uses devm-managed hwmon registration and dynamic attribute allocation.

## Integration points

- Registers as a PCI driver and exports hwmon power attributes under `fam15h_power`.
- Interacts with PCI functions D18F3, D18F4, and D18F5 via bus/device/function addressing from the matched F4 function.
- Uses CPU topology to sample one online CPU per compute unit.
- Power-management resume hooks reapply the BIOS workaround for the running-average range.

## Risks

- Power calculations depend on family/model-specific bitfield widths; using the wrong Carrizo-or-later path changes sign extension and TDP limit interpretation.
- `power1_average_show()` sleeps in a sysfs read for up to one second, and returns `0` on interruption or read failure rather than an error in several paths.
- Compute-unit arrays are sized to `MAX_CUS` and assume topology core IDs fit that bound.
- PCI config writes in `tweak_runavg_range()` modify firmware-programmed values to avoid bogus readings; this is intentional but hardware-sensitive.
- Average power uses live CPU online state; hotplug or offline compute units during the sampling window can reduce reported totals.

## Test/build signals

- Build should confirm x86 MSR/topology dependencies are available for the target architecture.
- Runtime probe should show a hwmon device only on the selected node, not on every matched northbridge in multi-node systems.
- Validation should read `power1_crit`, confirm conditional presence of `power1_input` and `power1_average`, test interval bounds, and exercise suspend/resume to verify the run-average quirk remains applied.
