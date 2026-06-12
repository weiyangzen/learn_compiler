# Research: sources/linux/include/linux/pstore_ram.h

## Purpose
Defines platform data for the RAM oops persistent-storage backend.

## Important APIs/Data Structures
`struct persistent_ram_ecc_info` describes ECC layout and parameters. `struct ramoops_platform_data` describes reserved memory address/size, per-record areas, maximum dump reason, flags, and ECC info. `RAMOOPS_FLAG_FTRACE_PER_CPU` selects per-CPU ftrace storage.

## Control Flow
Platform code supplies `ramoops_platform_data`; the ramoops backend consumes it to carve persistent RAM into dmesg, console, ftrace, and pmsg regions.

## Dependencies
Includes `linux/pstore.h` and uses physical addresses and kernel integer types.

## Integration Points
Board files, platform devices, reserved-memory setup, and the ramoops driver use this header.

## Risks
Reserved memory address, size, and ECC parameters must match hardware/firmware reservation. Bad sizing can corrupt adjacent memory or lose crash logs.

## Test/Build Signals
Ramoops probe tests, reserved-memory boot tests, crash-log persistence checks, and ECC configuration tests are relevant.
