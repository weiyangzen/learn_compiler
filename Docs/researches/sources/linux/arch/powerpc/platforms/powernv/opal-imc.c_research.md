# Research: sources/linux/arch/powerpc/platforms/powernv/opal-imc.c

## Purpose
`opal-imc.c` discovers OPAL In-Memory Collection (IMC) PMU units on PowerNV systems and turns device-tree-described counter blocks into Linux IMC PMU instances. It also exposes selected control block registers through debugfs for nest-domain devices.

## Important APIs/Data Structures
- `struct imc_pmu`: per-PMU state allocated by `imc_pmu_create()`, populated with domain, counter memory size, and optional mapped counter-memory descriptors.
- `struct imc_mem_info`: array stored in `pmu_ptr->mem_info` for nest counters; records chip ids and virtual base addresses.
- `imc_get_mem_addr_nest()`: parses `chip-id` and `base-addr` arrays and maps counter memory with `phys_to_virt()`.
- `init_imc_pmu()` and `unregister_thread_imc()`: external IMC PMU integration points from `asm/imc-pmu.h`.
- `opal_imc_counters_stop()`: firmware call used by shutdown and kdump-safe disable paths.

## Control Flow
- Probe entry is `opal_imc_counters_probe()` from the built-in platform driver.
- On kdump kernels, probe does not register PMUs; it only stops nest/core engines and exits.
- For each compatible IMC unit node, probe reads the `type` property, maps it to an IMC domain, allocates a PMU object, optionally maps nest counter memory, then calls `init_imc_pmu()`.
- The first successfully created nest PMU also triggers `export_imc_mode_and_cmd()`, which builds debugfs files for IMC mode/command registers.
- Shutdown only stops core and nest engines; the file explicitly leaves full PMU cleanup as future work.

## Dependencies
- Linux platform driver, OF parsing, debugfs, crash dump detection, CPU topology helpers.
- PowerPC/OPAL interfaces from `asm/opal.h`, `asm/imc-pmu.h`, and `asm/cputhreads.h`.
- Relies on device-tree constants such as `IMC_DTB_COMPAT`, `IMC_DTB_UNIT_COMPAT`, and unit `type`, `size`, `offset`, `chip-id`, `base-addr`, `cb_offset`.

## Integration Points
- Registered as `builtin_platform_driver(opal_imc_driver)`, so it is part of the built-in PowerNV boot path.
- Consumed indirectly by perf/PMU infrastructure through `init_imc_pmu()`.
- `opal.c` creates the IMC platform device via `opal_imc_init_dev()`.
- Debugfs output lands under `arch_debugfs_dir/imc`.

## Risks
- Counter memory is treated as directly addressable firmware-owned memory via `phys_to_virt()`, so bad DT data can point at the wrong region.
- Error paths free only part of the PMU state, and shutdown notes incomplete cleanup explicitly.
- `export_imc_mode_and_cmd()` exposes writable firmware control registers through debugfs, which is powerful but risky for unsupported runtime changes.
- Domain dispatch depends entirely on the DT `type` property; unknown types are silently skipped after warning.

## Test/Build Signals
- Built as a built-in OF platform driver, matched by `opal_imc_match`.
- Probe and shutdown logs are present for registration failures and stop failures.
- A reasonable runtime signal is successful creation of IMC debugfs nodes and PMU registration without the fallback `unregister_thread_imc()` path.
