# Research: sources/linux/drivers/net/ethernet/amazon/ena/ena_devlink.h

## Purpose

This header declares ENA devlink integration functions and defines how to retrieve the ENA adapter pointer from devlink private storage.

## Important APIs/Data Structures

- `ENA_DEVLINK_PRIV(devlink)` treats `devlink_priv(devlink)` as storage for a `struct ena_adapter *`.
- Public functions allocate, free, register, unregister, read devlink params, and disable the PHC devlink parameter.

## Control Flow

The header itself has no runtime flow. It exposes the lifecycle expected by the implementation: allocate devlink for an adapter, register it with a device, query or update params, unregister it, then free it.

## Dependencies

It includes `ena_netdev.h` for `struct ena_adapter` and `<net/devlink.h>` for devlink types and APIs. `ena_netdev.h` is outside the allowed file list and is treated as an external dependency visible from the include.

## Integration Points

`ena_devlink.c` implements the declarations. Netdev or PCI probe/teardown code can call these functions to attach devlink reload and PHC parameter handling to the ENA adapter.

## Risks

The private-data macro assumes devlink was allocated with enough private space for one adapter pointer and that the implementation stored it before use. A mismatch between allocation size and macro expectation would corrupt memory.

## Test/Build Signals

Build validates devlink type availability and prototype consistency. Runtime signals include successful devlink allocation, visible devlink instance registration, PHC parameter access, reload callbacks, and clean unregister/free.
