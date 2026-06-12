# Research: sources/linux/drivers/acpi/nfit/core.c

## Purpose
`core.c` is the main ACPI NFIT driver implementation for Linux persistent memory. It parses NFIT table subtables, constructs in-kernel models for DIMMs and SPA ranges, translates libnvdimm commands into ACPI DSM or label-method calls, registers regions and DIMMs with the nvdimm subsystem, and manages Address Range Scrub (ARS) scheduling, notifications, and teardown.

## Important APIs/Data Structures
`struct acpi_nfit_desc` is the driver-wide state container. It owns parsed NFIT lists, the `nvdimm_bus_descriptor`, ARS state, delayed work, DSM masks, and firmware-activation state shared with Intel helpers.

`struct nfit_mem`, `struct nfit_spa`, `struct nfit_memdev`, `struct nfit_dcr`, `struct nfit_flush`, and `struct nfit_idt` are the parsed/assembled per-object representations used to join NFIT subtables into DIMM and region objects.

Key entry points are `acpi_nfit_desc_init()`, `acpi_nfit_init()`, `acpi_nfit_ctl()`, `acpi_nfit_ars_rescan()`, `acpi_nfit_shutdown()`, and `__acpi_nfit_notify()`. The file also exports `nfit_spa_type()` and the UUID lookup helpers consumed by other NFIT pieces.

Sysfs attributes under the `nfit` group expose revision, bus DSM mask, scrub controls, and Intel firmware activation behavior.

## Control Flow
Module startup in `nfit_init()` validates ACPI structure sizes with `BUILD_BUG_ON()`, parses GUID constants, creates the dedicated `nfit` workqueue, registers the MCE decoder, and registers the ACPI platform driver.

Probe flow in `acpi_nfit_probe()` installs ACPI notify handling, fetches the NFIT table, allocates `acpi_nfit_desc`, and prefers runtime `_FIT` output over the static NFIT payload if available. It then hands the payload to `acpi_nfit_init()`.

`acpi_nfit_init()` is the core assembly path. On first use it initializes DSM capabilities and registers an `nvdimm_bus`. It then parses each NFIT subtable via `add_table()`, rejects unsupported deletion semantics, assembles DIMM views with `nfit_mem_init()`, registers DIMMs via `acpi_nfit_register_dimms()`, and finally registers SPA-backed regions with `acpi_nfit_register_regions()`.

Command dispatch flows through `acpi_nfit_ctl()`. It validates libnvdimm command envelopes, selects a DIMM or bus DSM family, prefers `_LSI`/`_LSR`/`_LSW` for label operations when available, otherwise evaluates `_DSM`, copies results back into the libnvdimm buffer shape, and translates firmware status into Linux errors with `xlat_status()`.

ARS handling is asynchronous. Initial registration probes ARS capabilities per SPA, optionally issues short scans immediately, and schedules background scrub work. `acpi_nfit_scrub()` polls `ND_CMD_ARS_STATUS`, records poison via `nvdimm_bus_add_badrange()`, starts continuation scans when the firmware reports overflow, and notifies regions when poison data changes.

Runtime updates land through `__acpi_nfit_notify()`: update events trigger `_FIT` re-evaluation and merge, while uncorrectable-memory notifications schedule short or long scrubs depending on `scrub_mode`.

Shutdown removes the descriptor from the global MCE-visible list, cancels scrub work, blocks new ARS work, and flushes the workqueue before bus teardown completes.

## Dependencies
Primary dependencies are ACPI table/DSM services, `libnvdimm`, `ndctl` command descriptions, sysfs/kernfs, workqueues, Linux resources/iomem registration, and the MCE notifier path.

It also depends on `intel.c` for Intel security and firmware-activation ops, and on the declarations in `nfit.h` and `intel.h`.

## Integration Points
The file is the bridge between firmware-described NFIT topology and the generic Linux nvdimm subsystem. It populates `nvdimm_bus`, `nvdimm`, and `nd_region` objects, exposes sysfs controls, and forwards poison events into region revalidation.

It integrates with ACPI notify delivery, machine-check handling, and platform firmware DSMs. It also advertises optional Intel bus and DIMM firmware ops when the corresponding DSM families are present.

## Risks
Table parsing is sensitive to firmware correctness; malformed lengths, mismatched range indices, or missing DCR/flush structures can prevent registration.

The update path explicitly rejects NFIT revisions that delete existing entries, so firmware hot-update support is additive only.

ARS has concurrency pressure from kernel background scrubs, userspace-triggered scrubs, BIOS-initiated scans, and MCE-triggered rescans. The code has explicit busy/cancel handling, but races here remain a major correctness surface.

Command-family selection is another risk point. Vendor DSMs are filtered, some commands are intentionally denied through ioctl, and incorrect family detection would expose the wrong ABI to userspace.

## Test/Build Signals
Build-time structure size checks in `nfit_init()` are strong ABI guards against ACPI header drift.

The file is wired into a real module/driver lifecycle through `module_init`, `module_exit`, and an ACPI platform driver for `ACPI0012`.

There are many runtime diagnostics (`dev_dbg`, `dev_err`, `WARN_ONCE`, `BUILD_BUG_ON`) but no selftests in this file. Practical validation signals are successful DIMM/region registration, sysfs `nfit` attributes, and stable ARS behavior under poison injection or real error paths.
