# Research: sources/linux/drivers/fpga/dfl-fme-br.c

## Purpose
- Implements an FPGA bridge driver for DFL FME partial-reconfiguration regions.
- Adapts generic FPGA bridge enable/disable operations to DFL AFU port enable/disable callbacks.

## Important APIs/Data Structures
- `struct fme_br_priv` stores platform data, cached port ops, and cached port feature-device data.
- `struct dfl_fme_br_pdata` supplies the DFL container device and target port ID.
- `fme_bridge_ops` exposes only `enable_set`.

## Control Flow
- Probe allocates private state, reads platform data, registers an FPGA bridge named `DFL FPGA FME Bridge`, and stores it as driver data.
- On first enable/disable request, the bridge locates the target port data from the DFL container and obtains registered port ops.
- Each bridge operation delegates to the AFU port `enable_set` callback for the selected port.
- Remove unregisters the bridge and releases the cached port ops reference.

## Dependencies
- Depends on FPGA bridge core, DFL container/port lookup helpers, AFU port ops registration, and platform data created by FME PR management.
- Requires the AFU port driver to have registered `dfl_fpga_port_ops`.

## Integration Points
- Created by `dfl-fme-pr.c` for every implemented FME port.
- Used by `dfl-fme-region.c` and generic FPGA region programming to quiesce a port during PR.

## Risks
- Port lookup is lazy; missing AFU port data or port ops causes runtime bridge failures rather than probe failure.
- Cached port data must remain valid across DFL device lifecycle events.
- Enable/disable semantics inherit AFU `disable_count` nesting behavior.

## Test/Build Signals
- Build requires `CONFIG_FPGA_DFL_FME_BRIDGE`.
- Runtime signals include successful bridge registration, PR flows calling bridge enable/disable, and correct cleanup of port ops on removal.
