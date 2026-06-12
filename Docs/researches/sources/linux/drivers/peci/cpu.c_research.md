# Research: sources/linux/drivers/peci/cpu.c

## Purpose
This file implements the PECI CPU client driver and exported CPU-oriented PECI helper APIs. It exposes convenience reads for temperature, package config, PCI config, endpoint PCI config, and endpoint MMIO, and creates auxiliary devices for CPU and DIMM temperature drivers when a supported Intel CPU is detected on the PECI bus.

## Important APIs/Data Structures
- Exported helpers: `peci_temp_read()`, `peci_pcs_read()`, `peci_pci_local_read()`, `peci_ep_pci_local_read()`, and `peci_mmio_read()`.
- `struct peci_cpu` holds the matched `struct peci_device` and `struct peci_device_id`.
- `peci_adev_types[]` lists auxiliary device kinds: `cputemp` and `dimmtemp`.
- `adev_alloc()` constructs auxiliary device names like `<type>.<cpu-suffix>` and IDs based on controller ID and PECI address.
- `peci_cpu_device_ids[]` maps Intel VFM constants to short suffixes such as `skx`, `icx`, `spr`, and `emr`.

## Control Flow
Read helpers allocate and execute a PECI request through request-layer helpers, validate completion codes when applicable, extract typed data from the response, free the request, and return errno-style status. On PECI CPU driver probe, the driver stores private state and attempts to add both auxiliary devices. Each auxiliary device is initialized, added, and registered with a devm cleanup action.

## Dependencies
This file depends on `request.c` for command construction and response extraction, `device.c` for PECI driver registration and matching, Linux auxiliary bus APIs, and `linux/peci-cpu.h` for the public CPU helper interface.

## Integration Points
The CPU driver binds through `module_peci_driver()` on the `peci` bus. Auxiliary devices are children of the PECI device, letting separate thermal drivers bind to CPU-specific `cputemp` or `dimmtemp` auxiliary names. Exported symbols use namespace `PECI_CPU` for consumers outside the PECI core.

## Risks
Auxiliary device registration failures are warned but non-fatal, so a CPU PECI device can bind without all expected thermal children. The helper functions assume callers understand which commands include completion codes; `peci_temp_read()` does not call `peci_request_status()` because GetTemp has no response completion code. The auxiliary device name depends on `id->data` being a valid string.

## Test/Build Signals
Useful build signals include namespace imports by downstream PECI CPU users and successful auxiliary bus linkage. Runtime signals include matching known Intel VFM values, creation of auxiliary child devices, successful temperature/config reads, and warning logs for failed auxiliary registration.
