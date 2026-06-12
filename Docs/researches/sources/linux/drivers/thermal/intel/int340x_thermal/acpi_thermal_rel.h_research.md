# Research: sources/linux/drivers/thermal/intel/int340x_thermal/acpi_thermal_rel.h

## Purpose
This header defines the ABI and in-kernel structures for Intel ACPI thermal relationship table handling.

## Important APIs/Data Structures
It defines ioctl commands for ART, TRT, and PSVT length/count/data retrieval using magic `'s'`. Kernel structures include `struct art`, `struct trt`, and `struct psvt`; user ABI structures include `struct art_object`, `struct trt_object`, and `struct psvt_object`.

## Control Flow
The header has no executable control flow. It supplies prototypes for `acpi_thermal_rel_misc_device_add()`, `acpi_thermal_rel_misc_device_remove()`, `acpi_parse_art()`, and `acpi_parse_trt()`.

## Dependencies
It depends on `<asm/ioctl.h>` and ACPI handle types from including translation units. It is paired with `acpi_thermal_rel.c` and INT3400 thermal code.

## Integration Points
User space relies on the ioctl numbers and packed field layout semantics. Kernel INT340x code includes the prototypes to register the misc device and parse relationship tables.

## Risks
Changing structure layout, ioctl numbers, or string lengths would break user ABI. The source/target device-name arrays assume ACPI single names. PSVT supports both integer and string control knobs, so consumers must inspect the type.

## Test/Build Signals
Signals include clean compilation of both C users, stable `sizeof()` expectations for ioctl buffers, and user-space tools successfully retrieving ART/TRT/PSVT data.
