# Research: sources/linux/drivers/acpi/nfit/nfit.h

## Purpose
`nfit.h` is the shared internal contract for the NFIT driver family. It centralizes UUID definitions, command-mask policy, ARS enums, and the core in-memory data structures that tie together parsed NFIT subtables, libnvdimm objects, and runtime scrub state.

## Important APIs/Data Structures
The two most important state carriers are `struct acpi_nfit_desc` and `struct nfit_mem`. `acpi_nfit_desc` owns the parsed topology, bus descriptor, work item, ARS buffers, DSM masks, and firmware-activation cache. `nfit_mem` is the per-DIMM assembled view joining memdev, DCR, flush, interleave, label, and family state.

Other key structures are `struct nfit_spa`, `struct nfit_dcr`, `struct nfit_bdw`, `struct nfit_idt`, `struct nfit_flush`, and `struct nfit_memdev`, each mirroring one NFIT subtable family.

The header also defines:
- UUID indices in `enum nfit_uuids`
- family command numbers in `enum nvdimm_family_cmds`
- bus-family commands in `enum nvdimm_bus_family_cmds`
- ARS flags/state enums
- standard and Intel-specific DSM command masks

Important exported interfaces include `acpi_nfit_init()`, `acpi_nfit_shutdown()`, `acpi_nfit_ctl()`, `acpi_nfit_desc_init()`, `acpi_nfit_ars_rescan()`, `__acpi_nfit_notify()`, `__acpi_nvdimm_notify()`, and the Intel helper declarations.

## Control Flow
The header itself contains almost no executable flow beyond a few small inline helpers. Its real control-flow role is architectural: it defines the state machine and object model that `core.c`, `mce.c`, and `intel.c` all manipulate.

For example, ARS work in `core.c` uses the scrub flags and `scrub_spa` fields from `acpi_nfit_desc`, while command dispatch relies on the family masks and per-DIMM `dsm_mask` in `nfit_mem`.

The inline helpers `__to_nfit_memdev()` and `to_acpi_desc()` hide common object conversions used throughout the NFIT code.

## Dependencies
The header depends on ACPI types, `libnvdimm`, `ndctl`, Linux workqueues, and GUID handling.

It is tightly coupled to the rest of the NFIT implementation and effectively defines the private ABI across NFIT source files.

## Integration Points
Every NFIT C file in this subset includes this header. It is the schema that lets the ACPI parser, the command path, the MCE notifier, Intel-specific helpers, and sysfs integration all speak about the same objects.

It also aligns the driver with the generic nvdimm subsystem by embedding `struct nvdimm_bus_descriptor` and referencing generic libnvdimm concepts like firmware-activation state.

## Risks
Because several enums and bitmasks encode firmware-visible command numbers, accidental renumbering would be dangerous.

The UUID indexing scheme intentionally aliases some values to libnvdimm family IDs; that is compact, but it makes the mapping logic subtle.

`struct acpi_nfit_desc` is a large shared mutable object. Any field-growth or semantic change here affects multiple files and lock domains.

## Test/Build Signals
Successful compilation across `core.c`, `intel.c`, and `mce.c` is the primary build signal for this header.

At runtime, correct DIMM/SPA assembly, DSM-family detection, ARS scheduling, and sysfs exposure all indirectly validate that the data layout declared here matches the implementation’s expectations.
