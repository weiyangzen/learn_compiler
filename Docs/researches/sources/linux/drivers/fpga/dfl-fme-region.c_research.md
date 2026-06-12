# Research: sources/linux/drivers/fpga/dfl-fme-region.c

## Purpose
- Implements the FPGA region driver for DFL FME partial-reconfiguration regions.
- Binds a DFL FME manager and bridge child into the generic FPGA region framework.

## Important APIs/Data Structures
- `fme_region_get_bridges()` resolves the bridge platform device into the region bridge list.
- `fme_region_probe()` consumes `struct dfl_fme_region_pdata`, obtains the FPGA manager, and registers a full FPGA region.
- `fpga_region_info` carries manager, compatibility ID, bridge getter, and private platform data.

## Control Flow
- Probe gets the manager from the manager child device, fills region info with the manager and compatibility ID, registers the FPGA region, and stores the region pointer.
- During region programming, the generic FPGA region core calls `get_bridges`, which adds the FME bridge device to the region bridge list.
- Remove unregisters the FPGA region and releases the manager reference.

## Dependencies
- Depends on FPGA manager, FPGA bridge, FPGA region core, platform devices, and FME PR platform data.
- Requires manager and bridge child devices to exist before or during region probe; manager lookup can defer probing.

## Integration Points
- Created by `dfl-fme-pr.c` for every implemented PR port.
- Used by `fme_pr()` to locate a region by port and call `fpga_region_program_fpga()`.

## Risks
- Probe defers when the manager is unavailable; child-device ordering must tolerate this.
- Bridge lookup depends on the bridge child device and region image info being valid at programming time.
- Manager compatibility ID is shared with the region, so stale or missing IDs affect bitstream compatibility checks.

## Test/Build Signals
- Build requires `CONFIG_FPGA_DFL_FME_REGION`.
- Runtime checks include region registration per port, deferred probe behavior, bridge list acquisition during PR, and manager reference release on removal.
