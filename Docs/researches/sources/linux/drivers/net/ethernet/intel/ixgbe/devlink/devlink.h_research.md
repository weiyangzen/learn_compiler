# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/devlink/devlink.h

## Purpose
This header declares ixgbe devlink helper entry points shared between the ixgbe core and the devlink implementation files.

## Important APIs/Data Structures
- `ixgbe_allocate_devlink(struct device *dev)` allocates a devlink instance and returns the private `ixgbe_adapter`.
- `ixgbe_devlink_register_port(struct ixgbe_adapter *adapter)` registers the physical devlink port.
- `ixgbe_devlink_init_regions(struct ixgbe_adapter *adapter)` creates devlink regions.
- `ixgbe_devlink_destroy_regions(struct ixgbe_adapter *adapter)` destroys devlink regions.

## Control Flow
There is no runtime control flow in the header. It defines the interface shape used by caller code to sequence devlink allocation, port registration, region creation, and teardown.

## Dependencies
The header expects `struct device` and `struct ixgbe_adapter` to be declared by including code. Implementations are split between `devlink.c` and `region.c`.

## Integration Points
The ixgbe probe/remove paths include this header to allocate devlink private adapter storage and manage devlink ports/regions. `devlink.c` provides allocation and port registration, while `region.c` provides region lifecycle functions.

## Risks
This header has no conditional stubs, so the Makefile must always include the matching devlink objects when ixgbe is built. Function call ordering matters outside this file: regions require an initialized `adapter->devlink`, and teardown should destroy regions before devlink private storage disappears.

## Test/Build Signals
Successful ixgbe linking confirms the declarations match the implementations. Runtime signals are devlink device creation, port registration, and region availability for supported devices.
