# Research: sources/linux/drivers/fpga/dfl-fme-mgr.c

## Purpose
- Implements the FPGA manager for DFL FME partial reconfiguration hardware.
- Programs PR bitstreams into FME PR registers, handles PR reset/status/error flow, and reports FPGA manager status bits.

## Important APIs/Data Structures
- `struct fme_mgr_priv` stores the PR register base and last PR error bits.
- Register definitions cover PR control, status, data, error, and interface compatibility ID registers.
- `fme_mgr_ops` provides FPGA manager `write_init`, `write`, `write_complete`, and `status` callbacks.
- `struct dfl_fme_mgr_pdata` may pass an already-mapped PR register base from FME PR management.

## Control Flow
- Probe uses platform data or maps resource 0, allocates a compatibility ID, reads it from hardware, and registers a full FPGA manager.
- `write_init` requires partial reconfiguration, resets the PR engine, waits for reset ack and idle status, clears previous errors, and writes the target PR region ID.
- `write` sets PR start, waits for PR data credits, rejects non-32-bit trailing data, and writes each 32-bit bitstream word to the data register.
- `write_complete` sets PR complete, waits for hardware to clear start, reads/clears PR errors, and returns success or `-EIO`.
- `status` maps latched PR error bits to generic FPGA manager status flags.

## Dependencies
- Depends on FPGA manager core, MMIO read/write, atomic polling, bitfield helpers, and DFL FME PR platform data.
- Uses 64-bit MMIO access helpers suitable for hardware register layout.

## Integration Points
- Child platform device is created by `dfl-fme-pr.c`; `dfl-fme-region.c` obtains this manager for each FPGA region.
- Generic FPGA region programming drives these callbacks during `DFL_FPGA_FME_PORT_PR`.

## Risks
- PR hardware accepts only 32-bit-aligned payloads; buffer sizing must align before this manager sees it.
- Credit polling uses tight microsecond loops and can timeout under stalled hardware.
- Region ID and compatibility ID must match the target port and bitstream or PR can fail with incompatible-image errors.

## Test/Build Signals
- Build requires `CONFIG_FPGA_DFL_FME_MGR`.
- Runtime signals include manager registration, compatibility ID exposure through the FPGA framework, PR reset/idle polling success, and accurate status after injected CRC/protocol/incompatibility errors.
