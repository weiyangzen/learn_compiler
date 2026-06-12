# Research: sources/linux/tools/testing/nvdimm/test/nfit.c

## Purpose
`nfit.c` implements a synthetic ACPI NFIT provider for libnvdimm testing. It builds fake NFIT tables, registers platform devices, emulates DIMM and bus DSM commands, injects ARS/badrange errors, models Intel SMART/security/firmware-update flows, and validates ACPI NFIT command handling without physical NVDIMM firmware.

## Important APIs/Data Structures
- `struct nfit_test` is the central per-instance state: embedded `acpi_nfit_desc`, platform device, fake NFIT buffer, DMA/resource arrays, ARS state, per-DIMM test devices, SMART/threshold data, badrange list, work item, and firmware state.
- `struct nfit_test_fw` models staged firmware state with context, received size, version, activation flags, and timing.
- `struct nfit_test_sec` stores per-DIMM security state, passphrases, overwrite timing, and extended security state.
- Static constants describe two NFIT instances: instance 0 has PMEM/BLK aliasing and optional hotplug expansion; instance 1 is a simpler legacy/virtual-CD style layout.
- `nfit_test_ctl()` is the provider command dispatcher for DIMM commands, bus commands, NFIT-family calls, and Intel-family calls.
- Allocation and lookup are handled by `test_alloc()`, `__test_alloc()`, `release_nfit_res()`, and `nfit_test_lookup()`, all using vmalloc plus a gen_pool-backed fake physical address range.

## Control Flow
Module init verifies test linkage through watermark calls, installs wrapper callbacks with `nfit_test_setup(nfit_test_lookup, nfit_test_evaluate_dsm)`, creates a workqueue and DIMM class, initializes the fake address pool, creates two platform devices, and registers `nfit_test_driver`. Probe optionally runs `nfit_ctl_test()` for command-path self-checks, allocates common per-instance arrays, calls the instance-specific allocator, fills the NFIT table with the instance-specific setup routine, initializes `acpi_nfit_desc`, and calls `acpi_nfit_init()`. For instance 0, probe then enables hotplug data, sends an NFIT notify event, and associates synthetic DIMM sysfs devices with `nfit_mem` objects for notification tests. Exit unregisters platform devices/driver, tears down wrappers, destroys the pool/workqueue, releases device references, and unregisters the test DIMM class.

## Dependencies
The file depends on ACPI NFIT internals (`nfit.h`, `intel.h`, `nd.h`, `nd-core.h`), libnvdimm command structures, genalloc/vmalloc, workqueues, mutexes, badrange helpers, and wrapper declarations from `nfit_test.h`. It uses `watermark.h` to ensure the test module is linked against mocked module symbols.

## Integration Points
The main integration point is the ACPI NFIT/libnvdimm stack through `acpi_nfit_desc_init()`, `acpi_nfit_init()`, `acpi_nfit_ctl()`, `acpi_nfit_shutdown()`, `__acpi_nfit_notify()`, and `__acpi_nvdimm_notify()`. The module also integrates with userspace-facing test controls through `nfit_test_dimm` devices exposing `handle`, `fail_cmd`, `fail_cmd_code`, and `lock_dimm`. Mock memory and resource wrappers call back into `nfit_test_lookup()` through the setup installed here.

## Risks
The table construction is offset-sensitive and relies on `WARN_ON(offset != t->nfit_size)` checks; adding or changing NFIT structures can silently desynchronize allocation sizes and fill logic if both are not updated. Command emulation has many buffer-size and variable-payload paths, especially firmware send-data and ND_CMD_CALL packaging, so off-by-one mistakes can affect test validity. Global arrays such as `dimm_sec_info`, `dimm_fail_cmd_flags`, and `last_activate` couple instances and can create cross-test state if initialization changes. Time-based ARS, overwrite, and firmware verification flows depend on jiffies and can be sensitive to test duration.

## Test/Build Signals
`nfit_ctl_test()` provides an internal probe-time signal for ACPI command result handling, ARS output sizing, extended status, clear-error, and firmware-activate businfo. Successful load should create synthetic NFIT buses and DIMM test devices, while sysfs failure injection should alter command returns. Clean build requires ACPI NFIT internals and libnvdimm test wrappers to be available.
