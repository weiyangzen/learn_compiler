# Research: sources/linux/drivers/fpga/dfl-fme-pr.c

## Purpose
- Implements FME partial-reconfiguration management for DFL devices.
- Creates FPGA manager, bridge, and region child platform devices and handles the FME PR ioctl that programs a port.

## Important APIs/Data Structures
- `struct dfl_fme_region`, `struct dfl_fme_bridge`, and platform-data structs are defined in `dfl-fme-pr.h` and used to track child devices.
- `fme_pr()` handles `DFL_FPGA_FME_PORT_PR`.
- `pr_mgmt_init()` and `pr_mgmt_uinit()` are exported through `fme_pr_mgmt_ops`.
- Child device names are `dfl-fme-mgr`, `dfl-fme-bridge`, and `dfl-fme-region`.

## Control Flow
- PR management init initializes FME region/bridge lists, creates one manager child for the PR feature, reads FME port capabilities, and creates bridge/region child devices for every implemented port.
- The PR ioctl validates userspace arguments and port ID, aligns buffer size to 32-bit PR bandwidth, copies the bitstream into vmalloc memory, allocates image info, finds the target FPGA region, installs image info with region ID, and calls `fpga_region_program_fpga()`.
- After programming, the code releases bridges obtained during programming so userspace can later reset a region by toggling the bridge.
- Uninit destroys regions, bridges, and manager children in reverse ownership order.

## Dependencies
- Depends on DFL FME private data, DFL UAPI, FPGA manager/bridge/region frameworks, vmalloc, user copy helpers, and FME header capability registers.
- Requires the child platform drivers implemented in `dfl-fme-mgr.c`, `dfl-fme-br.c`, and `dfl-fme-region.c`.

## Integration Points
- Registered as an FME subfeature in `dfl-fme-main.c`.
- Bridges DFL userspace PR ioctl calls into the generic FPGA region programming path.
- Uses AFU port bridge operations indirectly through created bridge devices.

## Risks
- The bitstream buffer is freed after `fpga_region_program_fpga()` returns, so programming must be synchronous with respect to `info->buf` use.
- Child creation is multi-step; error unwind must unregister already-created manager, bridges, and regions without leaking platform devices.
- Port count and implementation bits from FME capability registers must match actual enumerated AFU ports.
- Holding `fdata->lock` across region programming can serialize management operations but risks long lock hold times.

## Test/Build Signals
- Build signal is successful linkage into `dfl-fme.o`.
- Runtime tests should verify child manager/bridge/region devices per port, invalid port rejection, PR ioctl programming success/failure, bridge release after PR, and clean teardown on driver removal.
