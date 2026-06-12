# Research: sources/linux/drivers/soc/tegra/regulators-tegra20.c

## Purpose

This file implements a Tegra20 regulator coupler that keeps CPU, CORE, and RTC rails within hardware-safe voltage relationships across normal operation, suspend, and reboot. It uses fuse-derived speedo data and PMC domain synchronization state to select conservative minimum and nominal voltages.

## Important APIs/data structures

- `struct tegra_regulator_coupler`: wraps `struct regulator_coupler` and tracks attached core/cpu/rtc regulators, suspend/reboot notifiers, boot voltage floors, and requested/current mode flags.
- `tegra20_regulator_balance_voltage()`: regulator framework callback that balances coupled rails when CPU or CORE changes.
- `tegra20_cpu_voltage_update()` and `tegra20_core_rtc_update()`: implement sequencing and constraints for CPU, CORE, and RTC voltage updates.
- `tegra20_core_limit()`: holds CORE voltage at boot/safe levels until PMC reports core-domain state synced.
- `tegra20_cpu_nominal_uV()` and `tegra20_core_nominal_uV()`: derive suspend nominal voltages from `tegra_sku_info.soc_speedo_id`.
- Reboot and PM notifiers: force voltage synchronization to safe levels around restart and suspend/resume.

## Control flow

At `arch_initcall`, the file registers only on `"nvidia,tegra20"` machines. Regulators attach through device-tree boolean properties identifying core, rtc, and cpu rails. When the regulator framework asks the coupler to balance voltages, the callback validates that the rail is part of the Tegra20 coupling set and updates mode flags from notifier requests.

CPU voltage changes are sequenced differently for increases and decreases: on increases, CORE/RTC are raised first; on decreases, CPU is lowered before CORE/RTC are relaxed. CORE and RTC are adjusted in bounded steps respecting max-spread and the CPU-plus-margin requirement. RTC voltage changes are not directly permitted as the initiating rail.

## Dependencies

The file depends on the regulator coupler/driver/machine APIs, reboot and PM notifier chains, OF machine and regulator role properties, Tegra fuse speedo data, and `tegra_pmc_core_domain_state_synced()` from `pmc.c`.

## Integration points

The coupler expects regulator device nodes to carry `nvidia,tegra-core-regulator`, `nvidia,tegra-rtc-regulator`, or `nvidia,tegra-cpu-regulator`. It integrates with PMC state sync to release the initial CORE voltage clamp only when power-domain and OPP state are safe. It uses fuse speedo classification to choose suspend nominal voltages.

## Risks

Missing `max_spread` data for RTC/CORE falls back to 150 mV with an error, which may not match board constraints. If CPU has no consumers, the code pins CPU minimum to the current voltage to avoid dropping an active CPU, but that can prevent expected scaling. Voltage sequencing loops rely on constraints being satisfiable; conflicting DT limits can return `-EINVAL`. Reboot/suspend mode flags are split into requested and sampled booleans to avoid races, but notifier timing still affects final rail state.

## Test/build signals

Build coverage requires Tegra20 and regulator coupler support. Runtime signals include successful coupler registration, regulator attachment through DT properties, `core voltage initialized` and `voltage state synced` logs, no voltage constraint violation errors, and successful suspend/resume and soft reboot with rails restored to safe levels.
