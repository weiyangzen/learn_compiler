# Research: sources/linux/include/uapi/misc/pvpanic.h

## Purpose
Defines paravirtual panic event bits that a guest can expose to a hypervisor or virtual platform.

## Important APIs/data structures
Exports `PVPANIC_PANICKED`, `PVPANIC_CRASH_LOADED`, and `PVPANIC_SHUTDOWN` bit definitions.

## Control flow
Runtime users set or observe these bits when the guest panics, loads a crash kernel, or shuts down, allowing the host to react.

## Dependencies
Includes `linux/const.h` for `_BITUL()`.

## Integration points
Used by pvpanic device drivers, ACPI/platform device descriptions, and VMMs that monitor guest panic/shutdown state.

## Risks
Event bits must remain stable. Hosts may trigger automation from these signals, so false positives or missing writes affect recovery workflows.

## Test/build signals
Signals include guest panic notification tests, crash-kernel loaded signaling, shutdown notification, and VMM-side event observation.
