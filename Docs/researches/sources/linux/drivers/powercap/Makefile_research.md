# Research: sources/linux/drivers/powercap/Makefile

## Purpose
This Makefile maps powercap Kconfig symbols to the object files built under `drivers/powercap`.

## Important APIs and Data Structures
- `obj-$(CONFIG_DTPM)` builds `dtpm.o`.
- `obj-$(CONFIG_DTPM_CPU)` and `obj-$(CONFIG_DTPM_DEVFREQ)` build DTPM backends.
- `obj-$(CONFIG_POWERCAP)` builds the generic `powercap_sys.o`.
- RAPL, idle injection, and ARM SCMI entries map their Kconfig symbols to corresponding object files.

## Control Flow
There is no runtime flow. Kbuild expands each `obj-$()` assignment according to the resolved configuration and compiles/bundles the selected objects into built-in code or modules depending on symbol type.

## Dependencies
The file relies on dependency correctness in `Kconfig`. It assumes all object basenames match source files in the same directory.

## Integration Points
It is the build link between `drivers/powercap/Kconfig` and the C implementations such as `dtpm.c`, `idle_inject.c`, `arm_scmi_powercap.c`, and Intel RAPL files.

## Risks
Adding a Kconfig symbol without a Makefile entry results in silently unbuilt code. Adding an object here without matching Kconfig dependencies can create compile failures in unsupported configurations.

## Test and Build Signals
The primary signal is matrix-building relevant config combinations and verifying the expected objects appear in build logs or module outputs. `make drivers/powercap/` with selected configs should catch name mismatches.
