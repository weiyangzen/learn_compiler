# Research: sources/linux/drivers/platform/x86/msi-ec.c

## Purpose
This module supports MSI embedded-controller battery charge thresholds for a set of exact EC firmware versions. It contains firmware-specific EC address maps and registers ACPI battery sysfs attributes when a supported configuration is found.

## Important APIs/Data Structures
The central data is `struct msi_ec_conf conf`, selected from `CONFIGS[]`. Each configuration has an `allowed_fw` string list plus EC addresses for charge control, webcam, Fn/Win swap, cooler boost, shift mode, super battery, fan mode, CPU/GPU sensors, LEDs, and keyboard backlight. Only charge-control attributes are implemented in this file.

## Control Flow
Module init reads the EC firmware version from universal EC addresses, matches it against all allowed firmware arrays, copies the selected configuration, and registers an ACPI battery hook. The hook adds `charge_control_start_threshold` and `charge_control_end_threshold` to each battery. Attribute reads subtract firmware offsets; writes add offsets, validate against configured EC ranges, and write the EC byte. Exit unregisters the battery hook.

## Dependencies
It depends on EC read/write APIs, ACPI battery hooks, platform/x86 module infrastructure, and definitions from `msi-ec.h`.

## Integration Points
Battery devices receive the MSI threshold attributes through the ACPI battery hook. The module is DMI-described for MSI vendors but actual support is gated by EC firmware string matching.

## Risks
The address table is exact-firmware driven; unsupported firmware returns `-EOPNOTSUPP`. Many non-charge fields are described but not exposed here, and some addresses are marked unknown/unsupported. Wrong offsets or ranges could write unsafe EC values, so matching must remain conservative.

## Test/Build Signals
Build signals include successful EC and battery-hook linkage. Runtime tests should verify firmware-version reads, configuration selection, unsupported firmware rejection, battery attribute creation/removal, threshold read offset conversion, and range-checked writes.
