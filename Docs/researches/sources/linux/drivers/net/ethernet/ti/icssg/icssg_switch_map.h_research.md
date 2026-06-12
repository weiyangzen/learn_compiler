# Research: sources/linux/drivers/net/ethernet/ti/icssg/icssg_switch_map.h

## Purpose
`icssg_switch_map.h` defines ICSSG shared-memory offsets, firmware table locations, FDB sizing, link-speed encodings, TAS/preemption offsets, time-sync offsets, buffer pool offsets, R30 command offset, and PA statistics offsets used by the driver and firmware.

## Important APIs and Data Structures
There are no functions or C structures. Important constants include FDB sizing (`NUMBER_OF_FDB_BUCKET_ENTRIES`, `SIZE_OF_FDB`), firmware speed encodings, default VLAN offsets for host/P1/P2, VLAN table offset, descriptor memory ranges, time-sync offsets, TAS offsets, flow ID offsets, queue priority offsets, port speed offset, R30 command and buffer pool offsets, host RX queue context offsets, FDB command buffer offset, and PA stat register offsets.

## Control Flow
The header does not execute code. It defines the address map used by configuration, timestamp, stats, PVID, VLAN, FDB, preemption, and TAS-capable command paths.

## Dependencies
This header is standalone apart from basic preprocessor facilities. Its constants are consumed by `icssg_config.h`, `icssg_config.c`, `icssg_prueth.c`, `icssg_stats.h`, and switchdev paths.

## Integration Points
`icssg_config.c` uses descriptor, VLAN, buffer, R30, host RX context, speed, and FDB command offsets. `icssg_prueth.c` uses time-sync offsets for IEP clock operations and TX timestamps. `icssg_stats.h` maps PA stat names to these offsets. Switchdev and VLAN code indirectly use default VLAN and FDB table offsets through config helpers.

## Risks
This file is a firmware/hardware ABI map. Any wrong offset can cause silent shared-memory corruption or incorrect stats. Comments indicate fixed ICSSG sizes and firmware coupling, especially FDB bucket sizing and ageing behavior. Some defined areas, such as TAS and preemption offsets, may be used by code outside this listed subset; changing them requires full-driver audit.

## Test and Build Signals
Runtime validation includes successful firmware boot, VLAN/FDB operations, correct PVID behavior, TX timestamp and PTP settime/perout operation, hardware stats values, and no firmware crashes when queues and buffer pools are initialized.
