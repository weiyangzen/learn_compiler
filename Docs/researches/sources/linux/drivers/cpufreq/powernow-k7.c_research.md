# Research: sources/linux/drivers/cpufreq/powernow-k7.c

## Purpose
- Implements PowerNow support for AMD K7 mobile processors using either legacy BIOS PSB/PST tables or ACPI performance states.
- Builds a cpufreq table that couples frequency IDs (FID) and voltage IDs (VID) for safe transitions.

## Important APIs/Data Structures
- `struct psb_s` and `struct pst_s`: legacy BIOS table headers.
- `powernow_table`: dynamically allocated cpufreq table with FID in the low byte and VID in the high byte of `driver_data`.
- `fid_codes[]` and `mobile_vid_table[]`: decode hardware encodings.
- `change_FID()`, `change_VID()`, `powernow_decode_bios()`, and `powernow_acpi_init()`.

## Control Flow
- `powernow_init()` first calls `check_powernow()` to validate CPU capabilities and errata handling.
- `powernow_cpu_init()` recalibrates `cpu_khz`, derives the FSB from the current MSR state, then tries firmware discovery.
- If DMI quirks or `acpi_force` apply, it uses ACPI directly; otherwise it scans BIOS memory for `AMDK7PNOW!`, validates the matching PST, and falls back to ACPI if legacy parsing fails.
- After table construction, it computes transition latency and attaches the table to the policy.
- `powernow_target()` decodes the table entry into FID/VID and sequences the voltage/frequency transition while notifying the cpufreq core.

## Dependencies
- x86 MSRs for `MSR_K7_FID_VID_CTL` and `MSR_K7_FID_VID_STATUS`.
- Optional ACPI processor performance library.
- DMI for known-bad BIOS detection.
- Direct BIOS memory scanning via `phys_to_virt()`.

## Integration Points
- Registers as `"powernow-k7"`.
- Uses `acpi_processor_get_bios_limit` when ACPI support is enabled.
- Includes the companion header `powernow-k7.h` for MSR bitfield layouts.

## Risks
- Firmware quality is central: broken PSB/PST tables are explicitly handled and can disable scaling.
- A0 stepping errata change behavior for interrupts and half-multipliers.
- The legacy path depends on scanning physical BIOS memory and matching exact CPU/FSB tuples.
- Only CPU0 is accepted as a cpufreq policy target.

## Test/Build Signals
- `CONFIG_X86_POWERNOW_K7_ACPI` materially changes the discovery path and exported capabilities.
- The file contains DMI warnings for known-bad Acer firmware and explicit messages when ACPI/legacy discovery fails.
- `late_initcall(powernow_init)` delays registration until after earlier platform setup.
