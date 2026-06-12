# Research: sources/linux/drivers/fpga/dfl-fme-pr.h

## Purpose
- Defines shared data structures and platform device names for DFL FME partial-reconfiguration child devices.
- Provides the private contract among FME PR management, FME manager, FME bridge, and FME region drivers.

## Important APIs/Data Structures
- `struct dfl_fme_region` tracks a region platform device and its port ID.
- `struct dfl_fme_region_pdata` passes manager, bridge, and region ID data to a region child.
- `struct dfl_fme_bridge` tracks a bridge platform device.
- `struct dfl_fme_br_pdata` passes the DFL container device and port ID to bridge children.
- `struct dfl_fme_mgr_pdata` passes the mapped PR register base to the manager child.
- Device-name macros define `dfl-fme-mgr`, `dfl-fme-bridge`, and `dfl-fme-region`.

## Control Flow
- This header has no runtime execution; it defines the object graph that `dfl-fme-pr.c` creates and that the child platform drivers consume during probe.
- Manager, bridge, and region children communicate through these platform-data structs rather than global lookup.

## Dependencies
- Depends on platform-device types and DFL container types referenced through included or forward headers.
- Assumes the FME PR management feature owns lifetime of the child platform devices.

## Integration Points
- Included by `dfl-fme-pr.c`, `dfl-fme-mgr.c`, `dfl-fme-br.c`, and `dfl-fme-region.c`.
- Keeps platform-device naming synchronized with Kconfig/Makefile object split and module aliases.

## Risks
- Platform data layout drift would break child probes without necessarily changing UAPI.
- The region pdata documents `region_id`, but region creation currently relies mainly on platform device ID and image info region ID; future code must keep semantics clear.
- Device-name macro changes require matching platform driver aliases.

## Test/Build Signals
- Compile coverage of all FME PR child drivers catches declaration drift.
- Runtime signal is successful probe of all three child device types created by FME PR management.
