# Research: sources/linux/arch/x86/platform/atom/punit_atom_debug.c

## Purpose
`punit_atom_debug.c` is a diagnostic module for Intel Atom SoCs that exposes North Complex device power states through debugfs and warns during s2idle preparation when devices fail to quiesce.

## Important APIs/data structures
- `struct punit_device`: name/register/bit-shift descriptor for a power-managed block.
- Static device tables for Baytrail, Tangier, and Cherry Trail.
- `punit_dev_state_show()`: debugfs `seq_file` renderer using `iosf_mbi_read()`.
- `punit_s2idle_check()`: ACPI LPS0 pre-s2idle validation hook.
- `intel_punit_cpu_ids[]`: CPU match table selecting the right device layout.

## Control flow
Module init matches the running CPU, picks a device table, registers a debugfs directory/file, and optionally registers ACPI s2idle callbacks. Reads from debugfs iterate the chosen table and translate 2-bit hardware status fields into `D0`..`D0i3` strings. Module exit unregisters both the ACPI and debugfs hooks.

## Dependencies
It depends on IOSF MBI register reads, x86 CPU model matching, debugfs/seq_file helpers, and ACPI LPS0 registration when suspend support is enabled.

## Integration points
This file is optional debug instrumentation for Atom systems. It plugs into debugfs for operator visibility and ACPI s2idle checks for suspend diagnostics.

## Risks
It is observational code, but it still depends on correct register layouts per SoC family. A mismatched CPU table would produce misleading power-state diagnostics.

## Test/build signals
Build signals are `module_init`/`module_exit` and `MODULE_DEVICE_TABLE(x86cpu, ...)`. Runtime signals are the `punit_atom/dev_power_state` debugfs node and error logs when devices remain in `D0` before s2idle.
