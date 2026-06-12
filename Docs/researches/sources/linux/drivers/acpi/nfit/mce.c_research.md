# Research: sources/linux/drivers/acpi/nfit/mce.c

## Purpose
`mce.c` connects Linux machine-check decoding to NFIT poison handling. It watches for uncorrectable memory errors that land inside persistent-memory SPA ranges and converts them into badrange updates plus optional ARS rescans.

## Important APIs/Data Structures
The file is built around `nfit_handle_mce()` and the notifier block `nfit_mce_dec`. The only exported functions are `nfit_mce_register()` and `nfit_mce_unregister()`.

It depends on the NFIT core’s global descriptor list `acpi_descs`, the `acpi_desc_lock`, and per-descriptor SPA lists. It also uses `struct mce`, `struct acpi_nfit_desc`, and `struct nfit_spa`.

## Control Flow
The notifier path starts in `nfit_handle_mce()`. It immediately rejects irrelevant events by requiring a memory error, requiring it to be uncorrectable, and requiring the machine-check record to contain a usable physical address.

It then walks every registered NFIT descriptor under `acpi_desc_lock`, takes each descriptor’s `init_mutex`, and scans SPA entries for a persistent-memory range covering `mce->addr`.

On the first match, it:
- Computes the alignment from `MCI_MISC_ADDR_LSB`
- Records the bad physical range with `nvdimm_bus_add_badrange()`
- Notifies the corresponding region with `NVDIMM_REVALIDATE_POISON`
- Optionally triggers `acpi_nfit_ars_rescan()` if hardware-error scrubbing is enabled
- Marks the MCE as handled by setting `MCE_HANDLED_NFIT`

Registration and teardown are simple wrappers around the machine-check decode chain.

## Dependencies
The file depends on the x86 MCE framework, the NFIT core’s global registration list, and the libnvdimm region/badrange interfaces.

It assumes `nfit_spa_type()` and `acpi_nfit_ars_rescan()` semantics from the core driver.

## Integration Points
This is the direct bridge from CPU error reporting into persistent-memory poison tracking. Without it, kernel-detected media errors would not automatically feed back into the NFIT scrub and badblocks pipeline.

Its exported register/unregister functions are called from NFIT module init/exit in `core.c`.

## Risks
The handler assumes no meaningful SPA aliasing and stops at the first matching PMEM SPA. If firmware ever described overlapping ranges in unexpected ways, the rescan decision could be incomplete.

The code also depends on the machine-check address alignment bits being meaningful for the badrange size calculation.

Locking is careful but nontrivial because it crosses the global descriptor list and each descriptor’s init mutex in a notifier context.

## Test/Build Signals
This file has no standalone tests. Build validation comes from successful linkage with the MCE APIs and the NFIT core globals.

Runtime signals are observable poison revalidation after real or injected uncorrectable memory errors and the `MCE_HANDLED_NFIT` flag being set on handled machine-check records.
