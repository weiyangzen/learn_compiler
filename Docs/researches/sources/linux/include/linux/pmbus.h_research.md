# Research: sources/linux/include/linux/pmbus.h

## Purpose
Defines platform-data flags for PMBus hardware-monitoring and regulator devices.

## Important APIs/data structures
The central structure is `struct pmbus_platform_data`, containing a `flags` bitmask, `num_regulators`, and `reg_init_data`. Flags include `PMBUS_SKIP_STATUS_CHECK`, `PMBUS_WRITE_PROTECTED`, `PMBUS_NO_CAPABILITY`, `PMBUS_READ_STATUS_AFTER_FAILED_CHECK`, `PMBUS_NO_WRITE_PROTECT`, `PMBUS_USE_COEFFICIENTS_CMD`, `PMBUS_OP_PROTECTED`, and `PMBUS_VOUT_PROTECTED`.

## Control flow
Board or platform code supplies these flags before PMBus core probing. The PMBus core interprets them while detecting registers, configuring write protection, loading coefficients, and creating regulator support.

## Dependencies
The header uses `BIT()` from `linux/bits.h` and forward-referenced regulator init data.

## Integration points
It integrates PMBus hwmon drivers, regulator registration, board platform data, and chip-specific quirks for SMBus command behavior.

## Risks
Incorrect flags can make register detection unreliable, skip important fault checks, or attempt writes to protected chips. Regulator data must match `num_regulators`.

## Test/build signals
Compile PMBus drivers that include platform data. Hardware or emulation tests should cover unsupported register probing, status recovery after failed checks, write-protected chips, and regulator registration.
