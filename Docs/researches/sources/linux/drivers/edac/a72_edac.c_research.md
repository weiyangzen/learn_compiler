# Research: sources/linux/drivers/edac/a72_edac.c

## Purpose

This file implements an EDAC device driver for ARM Cortex-A72 L1 and L2 cache error reporting. It polls per-CPU syndrome system registers, clears them after reading, and reports correctable versus fatal cache/TLB errors through the EDAC device framework.

## Important APIs/Data Structures

- `struct mem_err_synd_reg`: temporary container for the two syndrome registers read from a CPU.
- `compat_mask`: global CPU mask of CPUs that both match `arm,cortex-a72` and advertise `edac-enabled` in DT.
- Key EDAC APIs:
- `edac_device_alloc_ctl_info()`
- `edac_device_add_device()`
- `edac_device_handle_ce()`
- `edac_device_handle_ue()`
- ARM/system APIs:
- `read_sysreg_s()` / `write_sysreg_s()` for syndrome registers
- `smp_call_function_single()` to read remote CPU state
- `for_each_possible_cpu()` / `for_each_cpu_and()`

## Control Flow

- Module init scans all possible CPUs, fetches each CPU node from DT, and adds matching `arm,cortex-a72` CPUs with `edac-enabled` into `compat_mask`.
- If no compatible CPUs are found, init returns success without registering anything.
- Otherwise it registers a synthetic platform device and then the platform driver.
- `a72_edac_probe()` allocates an `edac_device_ctl_info`, wires `a72_edac_check()` as the polling callback, and registers the EDAC device.
- At runtime `a72_edac_check()` iterates online compatible CPUs, invokes `read_errors()` on each target CPU, then `report_errors()` decodes syndrome bits into human-readable error classes and reports them as CE or UE events.
- `read_errors()` clears valid syndrome registers after capture so later polls only see new events.
- Remove and module-exit paths unregister the EDAC device, platform device, and platform driver.

## Dependencies

- Compile-time: ARM64, EDAC core, OF support, SMP support, system register access.
- Runtime: CPU DT nodes must exist, match `arm,cortex-a72`, and carry `edac-enabled`.
- Uses the EDAC device framework, not the memory-controller framework, because the hardware being monitored is cache/TLB logic rather than DIMMs.

## Integration Points

- Integrates with device tree CPU nodes rather than a normal MMIO-described platform device.
- Integrates with EDAC core as a two-block device (`L` with instances for L1-like and L2 reporting).
- Depends on remote CPU execution to access per-core syndrome registers correctly.

## Risks

- The driver only sees CPUs admitted into `compat_mask`; missing or incorrect DT properties silently disable coverage.
- It clears syndrome registers immediately after reading, so any parallel consumer of the same registers could race with EDAC.
- The module creates its own platform device in init. That is simple, but it means the driver’s lifetime is partly synthetic and not tied to a discoverable hardware node.
- Error decoding is intentionally narrow: L1 RAM ID values outside the known set are reported as `Unspecified`.

## Test/Build Signals

- Kconfig gates it behind `EDAC_CORTEX_A72` and `ARM64`; Makefile builds `a72_edac.o` when enabled.
- `MODULE_DEVICE_TABLE(of, ...)` advertises DT matching for `arm,cortex-a72`.
- There are no selftests in the file; practical verification would require hardware/firmware that sets the syndrome registers or a fault-injection path outside this driver.
