# Research: sources/linux/tools/testing/selftests/thermal/intel/power_floor/power_floor_test.c

## Purpose
Exercises Intel power floor sysfs notification support by enabling the feature, polling status, and disabling it on termination.

## Important APIs/Data Structures
Uses fixed sysfs paths `power_floor_enable` and `power_floor_status`, `pollfd`, signal handlers, `open`, `write`, `read`, and `poll`.

## Control Flow
Installs signal handlers, opens the enable/status attributes, writes enable, polls for status changes, reads short status strings, prints state transitions, and disables notifications through `power_floor_exit` on interrupt or termination.

## Dependencies
Depends on Intel thermal/power sysfs under PCI device `0000:00:04.0`, file permissions for sysfs writes, and x86 build gating from the Makefile.

## Integration Points
Integrated as `power_floor_test` in the Intel thermal selftest tree; it targets a hardware-specific driver ABI rather than a generic thermal interface.

## Risks
Hard-coded PCI address is the main portability risk. Error handling exits on missing sysfs files instead of emitting a kselftest skip, so unsupported hardware may appear as failure.

## Test/Build Signals
Build signal is x86-only compilation. Runtime signal is successful enable/poll/disable activity without sysfs errors.
