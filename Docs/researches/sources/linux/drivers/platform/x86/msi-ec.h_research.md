# Research: sources/linux/drivers/platform/x86/msi-ec.h

## Purpose
This header defines the MSI EC configuration schema used by `msi-ec.c`.

## Important APIs/Data Structures
It declares universal EC firmware address/length constants, sentinel values for unknown/unsupported addresses, and configuration structs for charge control, webcam, Fn/Win swap, cooler boost, shift mode, super battery, fan mode, CPU/GPU telemetry, LEDs, keyboard backlight, and the aggregate `struct msi_ec_conf`.

## Control Flow
There is no runtime control flow in the header. The fixed-size mode arrays make firmware tables easy to statically initialize.

## Dependencies
It includes Linux types and is consumed by the MSI EC implementation.

## Integration Points
`msi-ec.c` uses the structs to build per-firmware configuration tables and copy the selected table into `conf`.

## Risks
`MSI_EC_ADDR_UNKNOWN` and `MSI_EC_ADDR_UNSUPP` currently share the same value, so callers cannot distinguish the reason unless they preserve semantic context. Fixed-size mode arrays require terminators and limit table growth.

## Test/Build Signals
Build signals are correct initialization of all configuration structs in `msi-ec.c`. Runtime validation is indirect through firmware matching and threshold EC reads/writes.
