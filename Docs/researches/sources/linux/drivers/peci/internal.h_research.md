# Research: sources/linux/drivers/peci/internal.h

## Purpose
This header defines private interfaces shared by the PECI core implementation files. It centralizes address constants, request helpers, bus/device/controller declarations, PECI driver registration helpers, and the internal `struct peci_device_id` and `struct peci_driver` types.

## Important APIs/Data Structures
- `PECI_BASE_ADDR` and `PECI_DEVICE_NUM_MAX` define the CPU address scan range `0x30` through `0x37`.
- Request allocation, transfer, status, and typed response accessors are declared for `request.c` users.
- Command helper declarations cover GetDIB, GetTemp, package config reads, local PCI config reads, endpoint PCI config reads, and endpoint MMIO reads.
- `struct peci_device_id` contains `x86_vfm` and driver-private `data`.
- `struct peci_driver` wraps `struct device_driver` with PECI-specific `probe`, optional `remove`, and `id_table`.
- `module_peci_driver()` provides standard module init/exit boilerplate.

## Control Flow
There is no runtime control flow in the header, but it defines how PECI components call each other. Controller scanning calls device creation, device creation calls request helpers, bus matching inspects `peci_device_id`, and client drivers register through the provided macros.

## Dependencies
The header depends on Linux device and type definitions and on public PECI types from included users. Implementations rely on this file to avoid exposing core-only helpers through public headers.

## Integration Points
`core.c`, `device.c`, `request.c`, `sysfs.c`, and `cpu.c` all use declarations from this file. It also bridges PECI client drivers to the bus core by defining `peci_driver_register()` and `module_peci_driver()`.

## Risks
This header is the private ABI inside the PECI subsystem; changes to function signatures or address constants affect multiple files. `struct peci_device_id` matching is based solely on `x86_vfm`, so future matching dimensions would require coordinated bus match changes. The fixed request buffer limit is referenced indirectly through request helpers, so new commands must respect request-layer size constraints.

## Test/Build Signals
Build coverage should compile all PECI core objects together and at least one PECI client driver using `module_peci_driver()`. Namespace export/import warnings and missing prototypes are useful signals for accidental public/private API drift.
