# Research: sources/linux/arch/x86/kernel/acpi/cstate.c

## Purpose
This file implements x86 ACPI C-state support for FFH/`MWAIT` idle states and the bus-mastering policy that determines whether C3-style states need software cache or arbiter handling.

## Important APIs/Data Structures
- `acpi_processor_power_init_bm_check()` initializes `struct acpi_processor_flags` for cache-sharing and arbiter behavior.
- `acpi_processor_ffh_cstate_probe()`, `acpi_processor_ffh_play_dead()`, and `acpi_processor_ffh_cstate_enter()` are the main exported FFH hooks.
- `struct cstate_entry` stores per-CPU `MWAIT` hints by ACPI C-state index.
- `cpu_cstate_entry` is the per-CPU store; `mwait_supported[]` suppresses repeated logging for already-validated C-state types.

## Control Flow
- Bus-mastering policy is decided from vendor/family checks in `acpi_processor_power_init_bm_check()`: Intel, Centaur, Zhaoxin, and AMD Zen paths set `bm_check`/`bm_control` differently.
- `acpi_processor_ffh_cstate_probe()` validates that per-CPU storage exists, that the GAS bit offset matches the native beyond-halt path, then executes `acpi_processor_ffh_cstate_probe_cpu()` on the target CPU.
- The probe CPU path issues `cpuid(CPUID_LEAF_MWAIT)`, validates subtype availability and interrupt-break support, updates the ACPI state description, and records the `MWAIT` hint pair.
- Runtime entry is simple: `acpi_processor_ffh_cstate_enter()` uses `mwait_idle_with_hints()`, while `acpi_processor_ffh_play_dead()` uses `mwait_play_dead()`.
- `ffh_cstate_init()` allocates the per-CPU table for Intel, AMD, and Hygon boot CPUs; `ffh_cstate_exit()` frees it.

## Dependencies
- ACPI processor state structures from `<acpi/processor.h>`.
- CPUID, `MWAIT`, CPU vendor detection, `call_on_cpu()`, and per-CPU allocation helpers.

## Integration Points
- Generic ACPI processor-idle code calls the exported FFH probe and entry helpers.
- CPU hotplug/offline code can route a final idle transition through `acpi_processor_ffh_play_dead()`.
- The file affects idle-state descriptions and bus-mastering semantics seen by the rest of the ACPI processor subsystem.

## Risks
- Firmware may advertise FFH C-states the hardware does not implement; the file explicitly warns and rejects them.
- The probe assumes `MWAIT` interrupt-break support for deeper states; older or nonconforming hardware is rejected.
- Per-CPU state is keyed by ACPI C-state index, so mismatched indexing from callers would send wrong hints to `MWAIT`.

## Test/Build Signals
- `arch_initcall(ffh_cstate_init)` and `__exitcall(ffh_cstate_exit)` are the main lifecycle signals.
- `FW_BUG` and debug logs indicate mismatched `_CST` descriptions versus hardware CPUID capabilities.
- Multiple interfaces are exported with `EXPORT_SYMBOL_GPL`, showing this file is intended as a reusable backend.
