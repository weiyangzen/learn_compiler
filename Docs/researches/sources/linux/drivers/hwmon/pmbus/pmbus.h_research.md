# Research: sources/linux/drivers/hwmon/pmbus/pmbus.h

## Purpose
This header defines the shared PMBus register map, status bits, data formats, driver contract, regulator helper macros, and exported PMBus helper prototypes used by the chip drivers and core.

## Important APIs/Data Structures
`enum pmbus_regs` lists standard and virtual PMBus registers. Function bits such as `PMBUS_HAVE_VIN`, `PMBUS_HAVE_STATUS_VOUT`, `PMBUS_PHASE_VIRTUAL`, and `PMBUS_HAVE_SAMPLES` drive hwmon attribute creation. `enum pmbus_data_format` and `enum vrm_version` select conversion behavior. `struct pmbus_driver_info` is the central integration contract: pages, phases, formats, coefficients, feature masks, callbacks, regulators, custom groups, and timing delays.

## Control Flow
The header has no runtime control flow, but it defines callback semantics used by `pmbus_core.c`: chip callbacks return real values for custom handling, `-ENODATA` for generic fallback, and other negative errors to stop access. Virtual registers are declared for history, VMON, fan/PWM, and samples.

## Dependencies
It includes Linux bit operations, cleanup guards, and regulator definitions. It exposes namespace-exported PMBus helpers implemented by `pmbus_core.c`.

## Integration Points
Every listed chip driver includes this header to populate `pmbus_driver_info` and call `pmbus_do_probe()`. Regulator macros bind PMBus regulators to `pmbus_regulator_ops`.

## Risks
The callback return-code contract is central and easy to misuse; returning `-EINVAL` instead of `-ENODATA` changes whether the core falls back to standard registers. `PMBUS_PAGES` and `PMBUS_PHASES` bound array sizes for all drivers.

## Test/Build Signals
Compile errors in chip drivers often surface here as missing enum values, function bits, or prototype mismatches. Runtime behavior should be checked through drivers that exercise virtual registers, regulators, and custom callbacks.
