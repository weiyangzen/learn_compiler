# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/hw_atl/hw_atl_utils.c

## Purpose

`hw_atl_utils.c` implements common Atlantic hardware abstraction utilities above the raw LLH register-access layer. It handles firmware version selection, soft reset sequences, firmware RAM/mailbox transfers, RPC handshakes, MPI state and link status, permanent MAC address retrieval, chip-feature detection, statistics aggregation, register dumps, and FW 1.x power/Wake-on-LAN operations.

The file bridges the driver core and firmware-specific operations. It chooses `aq_fw_1x_ops` or `aq_fw_2x_ops` based on the actual firmware major/minor version and provides the FW 1.x implementation of the `aq_fw_ops` table.

## Important APIs/Data Structures

Public functions implemented here include:

- `hw_atl_utils_initfw()` selects firmware ops, initializes chip features, reads firmware version, and calls firmware init.
- `hw_atl_utils_soft_reset()` selects FLB or RBL reset flow and applies FW-version-specific pre-reset handling.
- `hw_atl_utils_fw_downld_dwords()`, `hw_atl_write_fwcfg_dwords()`, and `hw_atl_write_fwsettings_dwords()` transfer dwords between driver memory and firmware-accessible regions.
- `hw_atl_utils_fw_rpc_call()` and `hw_atl_utils_fw_rpc_wait()` implement the RPC transaction-id/length handshake.
- `hw_atl_utils_mpi_read_mbox()`, `hw_atl_utils_mpi_read_stats()`, and `hw_atl_utils_mpi_get_link_status()` read firmware mailbox/status data.
- `hw_atl_utils_get_mac_permanent()` reads MAC address data from firmware/efuse and generates a fallback if invalid.
- `hw_atl_utils_hw_chip_features_init()` maps MIF revision to driver chip feature bits.
- `hw_atl_utils_update_stats()` accumulates mailbox and DMA statistics into `self->curr_stats`.
- `hw_atl_utils_hw_get_regs()` fills an ethtool-style register buffer from a fixed MAC register list.
- `hw_atl_utils_get_fw_version()` reads the firmware version register.

Important local definitions:

- Firmware version constants `HW_ATL_FW_VER_1X` through `HW_ATL_FW_VER_4X`.
- MPI, RPC, MIF, boot, reset, and MAC/PHY register constants.
- `enum mcp_area` for config versus settings writes.
- `struct aq_hw_atl_utils_fw_rpc_tid_s`, a packed union view of RPC transaction id and payload length.
- `hw_atl_utils_hw_mac_regs[]`, the fixed register-dump address list.

The file relies on data structures from `hw_atl_utils.h`, especially `hw_atl_utils_mbox`, `hw_atl_utils_fw_rpc`, firmware state/rate enums, WOL RPC messages, and mailbox statistics layout.

## Control Flow

Firmware initialization:

1. `hw_atl_utils_initfw()` initializes chip feature flags from MIF ID.
2. It reads `self->fw_ver_actual`.
3. It matches the version with `hw_atl_utils_ver_match()`.
4. FW 1.x uses `aq_fw_1x_ops`; FW 2.x, 3.x, and 4.x use `aq_fw_2x_ops`.
5. The selected ops table is stored in `self->aq_fw_ops` and initialized.

Soft reset:

1. `hw_atl_utils_soft_reset()` polls boot indicators to identify active firmware boot path.
2. It records `self->rbl_enabled` based on boot exit code.
3. FW 1.x is forced to `MPI_DEINIT` before reset; FW 4.x may acquire two reset semaphores.
4. RBL devices enter `hw_atl_utils_soft_reset_rbl()`, while FLB devices enter `hw_atl_utils_soft_reset_flb()`.
5. Both reset paths manipulate low-level reset, SPI, PHY/MPI reset, and boot-status registers and return errors on timeout.

Firmware memory and RPC:

1. Download reads acquire the RAM semaphore, set MIF address, issue read commands, poll command/address completion, copy values, and release the semaphore.
2. Upload writes acquire the RAM semaphore, choose B1 scratchpad/interrupt or B0 MIF-command write flow, release the semaphore, and check hardware error flags.
3. RPC calls upload `self->rpc`, increment and publish a transaction id/length word, then firmware completion is polled through `HW_ATL_RPC_STATE_ADR`.
4. RPC wait handles firmware requests with length `0xFFFF`, validates lengths against `sizeof(self->rpc)`, and downloads reply payloads when requested.

Link/statistics:

1. MPI link status reads state/speed bits and maps firmware speed flags to Mbps.
2. Mailbox stats are read through firmware RAM. A0 has special synthetic octet/drop handling.
3. `hw_atl_utils_update_stats()` accumulates monotonic deltas only while link is up and separately reads 64-bit DMA counters through LLH helpers.

## Dependencies

Direct includes:

- `../aq_nic.h` for NIC configuration, stats, link status, firmware ops, WOL flags, and hardware structures.
- `../aq_hw_utils.h` for MMIO, polling helpers, error flags, and hardware feature tests.
- `hw_atl_utils.h` for public utility declarations and firmware/mailbox data structures.
- `hw_atl_llh.h` and `hw_atl_llh_internal.h` for named register helpers and selected register constants.
- `<linux/random.h>` for fallback UCP/MAC randomization seed generation.

External functions/macros used include `readx_poll_timeout_atomic`, `AQ_HW_SLEEP`, `aq_pr_err`, `aq_hw_err_from_flags`, `ATL_HW_IS_CHIP_FEATURE`, `get_random_bytes`, `ether_addr_copy`, `__swab32`, `ARRAY_SIZE`, `atomic_read`, `memcpy`, `memset`, `offsetof`, and kernel error codes.

## Integration Points

`hw_atl_utils.c` integrates low-level hardware access with the broader driver through `struct aq_hw_s` fields such as `chip_features`, `fw_ver_actual`, `aq_fw_ops`, `rpc`, `rpc_tid`, `rpc_addr`, `mbox_addr`, `settings_addr`, `rbl_enabled`, `aq_nic_cfg`, `aq_link_status`, `curr_stats`, `last_stats`, and `dpc`.

The exported `aq_fw_1x_ops` table binds FW 1.x firmware behavior to common driver operations: init, deinit, MAC retrieval, link-speed setting, MPI state setting, link-status update, power setting, RPC, settings writes, and WOL setup. Newer firmware versions are routed to `aq_fw_2x_ops`, declared in the header and defined outside this file.

The utility layer depends on LLH helpers for semaphores, reset-disable bits, global MIF ID, scratchpads, forced MCP interrupts, DMA drop counters, and DMA statistics. Conversely, chip-specific driver code can use these utility functions instead of directly handling firmware mailbox protocol.

## Risks

- Reset flows are register-sequence sensitive and rely on polling timeouts. Wrong timing, boot-status interpretation, or revision detection can leave hardware uninitialized.
- RAM semaphore handling is critical. Timeout fallback in download forcibly writes the semaphore and then checks ownership, which must match firmware expectations.
- Upload behavior differs between B0 and B1. Misdetected chip features can send mailbox writes through the wrong protocol.
- RPC length and transaction-id handling protects against oversized payloads, but incorrect firmware state or stale transaction IDs can still cause long timeouts.
- Stats accumulation assumes nondecreasing mailbox counters. Corrupted or wrapped counters suppress delta updates for that sample, while DMA counters are read independently.
- Permanent MAC fallback constructs a locally derived address when efuse data is invalid; this avoids multicast/zero addresses but still depends on uniqueness from scratch/random initialization.
- Several helper prototypes declared in `hw_atl_utils.h`, such as generic power/deinit/WOL entry points and FW 2.x ops, are integrated here only through FW 1.x or external definitions, so link coverage must include the broader driver build.

## Test/Build Signals

Build signals should verify the FW ops table shape, prototypes in `hw_atl_utils.h`, access to `struct aq_hw_s` fields, and LLH helper availability. A full driver build is needed because this file depends on structs, macros, and firmware ops from neighboring Atlantic code.

Runtime validation should cover FW 1.x, 2.x/3.x/4.x version selection, RBL and FLB reset paths, B0 and B1 mailbox writes, RAM semaphore timeout behavior, RPC request/reply handling, MPI link-speed mapping, MAC address retrieval with valid and invalid efuse data, stats update while link is up and down, register dumps, and WOL power transition on FW 1.x. Timeout/error logs such as reset, kickstart, semaphore, and invalid RPC length messages are important diagnostics.
