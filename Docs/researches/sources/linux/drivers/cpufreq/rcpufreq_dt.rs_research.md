# Research: sources/linux/drivers/cpufreq/rcpufreq_dt.rs

## Purpose
- Reimplements the generic `cpufreq-dt` driver in Rust using kernel Rust abstractions.
- Uses OPP tables, optional regulator naming, and shared-policy discovery to provide generic device-tree-based cpufreq support.

## Important APIs/Data Structures
- `CPUFreqDTDevice`: stores the OPP table, cpufreq frequency table, mask, config token, and clock handle.
- `CPUFreqDTDriver`: implements both `cpufreq::Driver` and `platform::Driver`.
- Helper functions `find_supply_name_exact()` and `find_supply_names()`.

## Control Flow
- Platform `probe()` registers a foreign-owned cpufreq registration object tied to the platform device.
- `cpufreq::Driver::init()` gets the CPU device, optionally configures regulator names, determines the set of shared CPUs from OPP metadata or fallback logic, initializes the OPP table from DT or dynamic registration, computes transition latency, sets policy properties, installs the generated frequency table and clock, and returns an `Arc<CPUFreqDTDevice>` as policy data.
- `target_index()` reads the selected frequency from the OPP-backed table and calls `opp_table.set_rate(freq)`.
- `verify()`, `suspend()`, `get()`, and `register_em()` delegate to generic cpufreq helpers.

## Dependencies
- Rust kernel crates for cpufreq, OPP, clocks, OF, CPU discovery, and platform drivers.
- Device-tree OPP bindings, including optional `operating-points-v2` sharing metadata.

## Integration Points
- Registers as `"cpufreq-dt"` via `module_platform_driver!`.
- Matches the OF compatible `"operating-points-v2"`.
- Supports cooling-device registration and boost enablement through cpufreq flags.

## Risks
- The fallback sharing path intentionally broadens the mask to all CPUs for legacy DT compatibility, which can hide topology mistakes in old trees.
- Correct lifetime management depends on Rust objects outliving C consumers of the raw frequency table and clock pointers; the code relies on that explicitly.

## Test/Build Signals
- The driver sets `NEED_INITIAL_FREQ_CHECK` and `IS_COOLING_DEV`.
- Probe defers if OPP discovery returns `EPROBE_DEFER`; otherwise it tolerates dynamically added OPP tables.
- Rust trait implementations provide strong compile-time checks for the driver contract.
