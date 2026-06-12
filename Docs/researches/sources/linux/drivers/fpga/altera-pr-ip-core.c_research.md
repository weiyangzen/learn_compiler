# Research: sources/linux/drivers/fpga/altera-pr-ip-core.c

## Purpose
- Implements the shared FPGA manager logic for Altera Partial Reconfiguration IP.
- Streams partial bitstreams into the PR data register and tracks PR status/error states through the CSR register.

## Important APIs/Data Structures
- `struct alt_pr_priv` stores the MMIO base for the PR IP.
- CSR bit definitions encode start control and status states such as reset, PR error, CRC error, bad bits, in-progress, and success.
- `alt_pr_ops` provides FPGA manager `state`, `write_init`, `write`, and `write_complete` callbacks.
- `alt_pr_register()` is exported so platform or other bus wrappers can register a manager around a mapped PR IP instance.

## Control Flow
- `write_init` requires `FPGA_MGR_PARTIAL_RECONFIG`, rejects an already-started PR operation, and sets the PR start bit.
- `write` pushes complete 32-bit words to the data register, writes a masked final partial word when needed, and checks for write errors after each buffer.
- `write_complete` polls manager state until PR success, PR error, or the configured timeout.
- `state` decodes CSR status bits into FPGA manager states and logs specific error categories.
- Registration allocates private state, logs initial status, and calls `devm_fpga_mgr_register()`.

## Dependencies
- Depends on FPGA manager core, MMIO read/write helpers, delay polling, and the public `linux/fpga/altera-pr-ip-core.h` declaration.
- Requires callers to supply a valid mapped register base.

## Integration Points
- The platform wrapper uses `alt_pr_register()` for `altr,a10-pr-ip`.
- FPGA region code can use the registered manager for partial reconfiguration when image flags include `FPGA_MGR_PARTIAL_RECONFIG`.

## Risks
- Partial trailing-word writes cast the input buffer to `u32 *`; unaligned buffers or endianness assumptions need to match firmware format and CPU access behavior.
- The status mask is compared against already-shifted symbolic values; any hardware encoding drift changes state mapping.
- Completion relies on `config_complete_timeout_us`; too-small image timeouts cause false failures.

## Test/Build Signals
- Build requires `CONFIG_ALTERA_PR_IP_CORE`.
- Runtime signals include manager registration, PR start rejection for invalid flags, successful `PR_SUCCESS`, and error logs for CRC, PR, or bad-bit status.
