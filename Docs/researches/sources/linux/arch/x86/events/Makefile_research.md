# Research: sources/linux/arch/x86/events/Makefile

## Purpose
Selects the top-level x86 perf-event implementation objects and vendor subdirectories.

## Important APIs/Data Structures
The file always builds `core.o`, `probe.o`, `utils.o`, and the `amd/` subdirectory, optionally adds `rapl.o` and `msr.o`, and conditionally includes `intel/` and `zhaoxin/` subdirectories based on CPU support symbols.

## Control Flow
Kbuild expands each `obj-*` line according to config symbols such as `CONFIG_PERF_EVENTS_INTEL_RAPL`, `CONFIG_X86_LOCAL_APIC`, and CPU-vendor toggles.

## Dependencies
Depends on Kconfig-selected symbols and on the subordinate per-vendor Makefiles. The AMD subtree is unconditional at this level, but its own Makefile handles finer-grained feature selection.

## Integration Points
This file is the build-time fan-out point for x86 architecture perf support. It ties the generic x86 perf core to vendor-specific PMU backends.

## Risks
Because this is a small selector file, risks mostly involve accidental omission or duplication of subtrees under certain configs. Such mistakes generally surface as missing PMU features or link failures.

## Test/Build Signals
Signals are correct object/subdirectory inclusion for each CPU vendor and local-APIC combination. Runtime confirmation comes from the expected PMUs appearing in `/sys/bus/event_source/devices` and in perf tooling output.
