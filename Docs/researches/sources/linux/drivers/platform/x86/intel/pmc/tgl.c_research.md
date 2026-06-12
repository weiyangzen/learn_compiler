# Research: sources/linux/drivers/platform/x86/intel/pmc/tgl.c

## Purpose
`tgl.c` defines Tiger Lake PMC platform data and low-power requirement discovery through an ACPI DSM. It supports both LP and H style maps and exposes `tgl_l_pmc_dev` and `tgl_pmc_dev` for CPU matching.

## Important APIs/Data Structures
- `tgl_lpm_maps` groups clocksource, power-gating, D3, VNN request, misc, and signal status maps.
- `tgl_reg_map` and `tgl_h_reg_map` describe Tiger Lake LP/H register maps. The H map adds PSON residency metadata.
- `pmc_core_get_tgl_lpm_reqs()` evaluates the ACPI S0ix DSM and stores a buffer of LPM requirement registers in the primary `struct pmc`.
- `tgl_core_init()` wraps `generic_core_init()` and then attempts ACPI requirement discovery.
- `tgl_l_pmc_dev` and `tgl_pmc_dev` use Cannon Lake suspend/resume callbacks.

## Control Flow
`core.c` selects the LP or H descriptor by CPU model. `tgl_core_init()` initializes the primary PMC through the generic path, then calls `pmc_core_get_tgl_lpm_reqs()`. The DSM path obtains the ACPI companion, parses the S0ix DSM UUID, evaluates function 1, verifies that the returned buffer length equals `LPM_MAX_NUM_MODES * num_maps * 4`, allocates device-managed memory, copies the buffer, and assigns `pmc->lpm_req_regs`.

## Dependencies
The file depends on `core.h` for shared Cannon Lake maps, TGL offsets, and common callbacks. It uses ACPI DSM support through headers included by `core.h` and relies on the platform firmware exposing the S0ix DSM for substate requirements.

## Integration Points
`core.c` maps Tiger Lake, Rocket Lake, Alder Lake-L, Tremont, Gracemont, and Raptor Lake-P style entries to these descriptors in some cases. Debugfs `substate_requirements` is available only if the DSM returns valid data. PSON residency debugfs is gated by the H map and an ACPI property checked in `core.c`.

## Risks
Firmware DSM data is optional and size-sensitive. A malformed buffer is ignored, leaving no requirement debugfs file. The LP and H maps duplicate many fields, so changes must be made consistently. Reusing these descriptors for multiple CPU families assumes register compatibility.

## Test/Build Signals
Build signal is successful PMC core compilation with TGL support. Runtime signals include valid `substate_residencies`, `substate_status_registers`, optional `substate_requirements`, and optional `pson_residency_usec` on platforms with the ACPI property enabled.
