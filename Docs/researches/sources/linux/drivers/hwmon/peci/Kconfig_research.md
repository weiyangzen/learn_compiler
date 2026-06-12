# Research: sources/linux/drivers/hwmon/peci/Kconfig

## Purpose
This Kconfig fragment defines the hwmon PECI temperature client options for Intel CPU and DIMM sensors.

## Important APIs/Data Structures
- `SENSORS_PECI_CPUTEMP` enables the generic Intel PECI CPU temperature monitoring client.
- `SENSORS_PECI_DIMMTEMP` enables the generic Intel PECI DIMM temperature monitoring client.
- Hidden symbol `SENSORS_PECI` is selected by both clients and represents common PECI hwmon support.

## Control Flow
There is no runtime control flow. At configuration time, selecting either visible client requires `PECI`, selects `PECI_CPU`, and selects the shared `SENSORS_PECI` symbol. The resulting symbols control which objects the PECI hwmon Makefile builds.

## Dependencies
- Both visible options depend on the kernel PECI subsystem.
- Both select `PECI_CPU`, reflecting their use of auxiliary devices and helpers from the PECI CPU layer.

## Integration Points
- Feeds `sources/linux/drivers/hwmon/peci/Makefile`, where `SENSORS_PECI_CPUTEMP` maps to `peci-cputemp.o` and `SENSORS_PECI_DIMMTEMP` maps to `peci-dimmtemp.o`.
- The help text documents module names `peci-cputemp` and `peci-dimmtemp`.

## Risks
- Missing `PECI_CPU` selection would break the auxiliary-driver based clients; the Kconfig currently guards against that.
- The hidden `SENSORS_PECI` symbol has no object by itself in the listed Makefile, so new shared code would need matching build integration.

## Test/Build Signals
- Configuration checks should verify that enabling each visible symbol selects `PECI_CPU` and emits the expected module object.
- Useful build variants include CPU-only, DIMM-only, both built-in, and both modular configurations.
