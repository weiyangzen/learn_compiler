# Research: sources/linux/drivers/net/ethernet/meta/fbnic/fbnic_debugfs.c

## Purpose
`fbnic_debugfs.c` exposes fbnic diagnostic state through debugfs. It creates per-device and per-NAPI-vector files for descriptor rings, classifier tables, firmware mailbox descriptors, firmware logs, and PCIe statistics.

## Important APIs/Data Structures
- `fbnic_dbg_init()` and `fbnic_dbg_exit()` create and remove the driver root debugfs directory.
- `fbnic_dbg_fbd_init()` and `fbnic_dbg_fbd_exit()` create per-PCI-device files such as `pcie_stats`, `mac_addr`, `tce_tcam`, `act_tcam`, `ip_src`, `ip_dst`, `ipo_src`, `ipo_dst`, `fw_mbx`, and `fw_log`.
- `fbnic_dbg_nv_init()` and `fbnic_dbg_nv_exit()` create per-NAPI-vector ring files for Tx work queues, Tx completion queues, Rx buffer descriptor queues, and Rx completion queues.
- Descriptor show helpers decode `struct fbnic_ring` entries using CSR descriptor masks for TWD, TCD, BDQ, and RCD formats.
- Classifier show helpers read `fbd->mac_addr`, `fbd->act_tcam`, and IPv6-style address tables.
- Firmware helpers display mailbox descriptor rings via `__fbnic_mbx_rd_desc()` and logs via `struct fbnic_fw_log_entry`.

## Control Flow
Initialization creates a root directory once, then a per-device directory when a device is initialized. NAPI vector initialization adds queue-specific debug files based on queue triads. Opening a descriptor file chooses the correct show function from the ring doorbell offset. Reads produce a single seq-file snapshot by printing software ring state, hardware head/tail state, and each descriptor. Device-level files read current in-memory classifier tables, mailbox descriptors, firmware log lists, or refresh PCIe stats before printing.

## Dependencies
- Linux debugfs and seq_file APIs.
- `fbnic.h` and `fbnic_txrx.h` for device, NAPI vector, queue triad, ring, and helper definitions.
- CSR descriptor and register masks from `fbnic_csr.h`.
- Firmware log infrastructure from `fbnic_fw_log.h` through `fbnic.h`.
- `rtnl_lock()` for PCIe stats refresh through `fbnic_get_hw_stats()`.

## Integration Points
- Ring debug files integrate with queue allocation and NAPI vector lifecycle.
- `fw_mbx` depends on the firmware mailbox layout maintained by `fbnic_fw.c`.
- `fw_log` reads the circular in-memory log buffer populated by firmware TLV parsing and devlink health reports.
- Classifier files mirror state programmed by MAC/RPC and ethtool NFC paths.
- `pcie_stats` integrates with hardware stats collection and exposes PUL outbound counters.

## Risks
- Debugfs reads inspect live queue memory and hardware pointers; data can be transient and may not be consistent with concurrent device activity.
- Descriptor decoding depends on exact CSR masks; stale definitions can produce misleading diagnostics.
- `fw_log` holds a spinlock while formatting all entries, so very large output could increase interrupt-disabled time.
- The file contains suspicious duplicated code lines in `fbnic_dbg_ipo_src_show()`, which does not change behavior but signals possible copy/paste drift.

## Test/Build Signals
- Build signals include successful compilation with debugfs, seq_file, and fbnic descriptor definitions.
- Runtime signals are the presence of expected debugfs files under the driver root, readable ring files after NAPI setup, non-error `fw_log` once logging is initialized, and plausible mailbox descriptor output.
- Useful validation includes reading files while the device is up/down and confirming no oops occurs when descriptor rings are unallocated.
