# Research: sources/linux/drivers/infiniband/hw/mana/counters.h

## Purpose
This header defines MANA RDMA counter indexes and declares the RDMA hardware stats entry points.

## Important APIs/data structures
- `enum mana_ib_port_counters` defines the index order for VF/port statistics.
- `enum mana_ib_device_counters` defines the index order for device statistics.
- Public functions allocate port/device stats and refresh stats through `mana_ib_get_hw_stats()`.

## Control flow
The header has no runtime control flow. Its enum order is used as array indices in `counters.c` descriptor tables and response-to-stats assignments.

## Dependencies
It includes `mana_ib.h`, which in turn supplies RDMA core and MANA command declarations. That creates a circular-looking include relationship, but include guards make it workable in this driver.

## Integration points
`device.c` references the declared functions when registering RDMA stats operations. `counters.c` uses the enums to label and fill `rdma_hw_stats`.

## Risks
Any enum insertion or reordering must be mirrored in descriptor arrays and response assignment code. The header includes the broad provider header, so changes can increase compile coupling.

## Test/build signals
Successful compile validates declarations against `counters.c`. Runtime validation is that each exported stat name maps to the intended firmware response field.
