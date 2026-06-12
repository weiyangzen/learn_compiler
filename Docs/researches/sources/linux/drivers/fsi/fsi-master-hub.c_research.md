# Research: sources/linux/drivers/fsi/fsi-master-hub.c

## Purpose
This FSI client driver exposes a hub engine as a downstream FSI master. It lets a discovered FSI device expand the topology by creating another master with multiple downstream links.

## Important APIs/Data Structures
`struct fsi_master_hub` embeds `struct fsi_master`, stores the upstream `struct fsi_device`, and records the slave-relative address range used for downstream link windows. It uses FSI master register definitions from `fsi-master.h`.

## Control Flow
Probe reads `FSI_MVER` from the upstream hub engine to determine link count, claims the downstream address range, allocates the hub object, initializes master callbacks, runs `hub_master_init()`, registers the master, and takes an extra reference for remove. Downstream read/write callbacks require slave ID 0, add hub base and per-link offset, then call `fsi_slave_read()` or `fsi_slave_write()` on the upstream slave. Link enable writes set/clear enable registers and delays for setup.

## Dependencies
The driver depends on FSI client APIs, FSI master registration, OF node propagation, and the shared master register constants.

## Integration Points
It binds to FSI engine type `0x1c` with any version. Once registered, the FSI core scans its downstream links like any other master, allowing chained FSI topologies.

## Risks
The range claim function in core does not detect overlapping claims, so topology/resource assumptions matter. `hub_master_init()` return value is not checked in probe. Only slave ID 0 is supported by the callbacks.

## Test/Build Signals
Runtime signals include matching a hub engine, successful `FSI_MVER` read, master registration, downstream scan activity, and device removal releasing the claimed range and master reference.
