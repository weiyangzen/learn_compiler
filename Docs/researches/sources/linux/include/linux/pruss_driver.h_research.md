# Research: sources/linux/include/linux/pruss_driver.h

## Purpose
Defines the PRU-ICSS subsystem API used by TI PRUSS clients to access shared memory regions and configure PRU-specific mux and datapath settings.

## Important APIs/Data Structures
Key enums are `pruss_gp_mux_sel`, `pruss_gpi_mode`, `pru_type`, and `pruss_mem`. `struct pruss_mem_region` describes mapped PRUSS memory. `struct pruss` stores device, cfg regmap, memory regions, in-use tracking, lock, and clock mux handles.

## Control Flow
When `CONFIG_TI_PRUSS` is enabled, clients call `pruss_get()`, request/release memory regions, and configure mux, GPI mode, MII_RT, and XFR support. Otherwise all operational calls return `-EOPNOTSUPP`, and `pruss_get()` returns an error pointer.

## Dependencies
Depends on mutexes, remoteproc PRUSS IDs, types, and error-pointer helpers; references device, regmap, clk, and rproc objects.

## Integration Points
Remoteproc PRU clients and platform drivers use this to coordinate PRUSS parent resources.

## Risks
Memory-region ownership is tracked by `mem_in_use`; callers must release requested regions and serialize configuration through the PRUSS lock implementation.

## Test/Build Signals
Build with and without `CONFIG_TI_PRUSS`; runtime probe tests should cover memory request conflicts, mux configuration, and disabled-stub handling.
