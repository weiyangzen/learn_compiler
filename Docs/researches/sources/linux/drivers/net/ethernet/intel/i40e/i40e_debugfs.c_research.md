# Research: sources/linux/drivers/net/ethernet/intel/i40e/i40e_debugfs.c

## Purpose
`i40e_debugfs.c` provides debugfs control and inspection files for i40e when `CONFIG_DEBUG_FS` is enabled. It exposes a per-driver root and per-PF directories with `command` and `netdev_ops` write-only command files for dumping driver state, manipulating test VSIs/relays/PVIDs, forcing resets, reading/writing registers, sending AdminQ commands, controlling LLDP, reading NVM, and invoking selected netdev operations.

## Important APIs and Data Structures
- Public lifecycle APIs are `i40e_dbg_init`, `i40e_dbg_exit`, `i40e_dbg_pf_init`, and `i40e_dbg_pf_exit`.
- Debug command handlers are `i40e_dbg_command_write` for driver/hardware commands and `i40e_dbg_netdev_ops_write` for selected netdev operation triggers.
- Dump helpers include `i40e_dbg_dump_vsi_seid`, `i40e_dbg_dump_vsi_no_seid`, `i40e_dbg_dump_aq_desc`, `i40e_dbg_dump_desc`, `i40e_dbg_dump_eth_stats`, `i40e_dbg_dump_veb_seid`, `i40e_dbg_dump_veb_all`, `i40e_dbg_dump_vf`, and `i40e_dbg_dump_vf_all`.
- `enum ring_type` distinguishes Rx, Tx, and XDP ring descriptor dumps.
- `i40e_dbg_root` holds the global debugfs root dentry; each PF stores its directory in `pf->i40e_dbg_pf`.

## Control Flow
- `i40e_dbg_init` creates the top-level debugfs directory, and `i40e_dbg_pf_init` creates per-PF `command` and `netdev_ops` files with PF private data.
- Command writes copy a single user write into a temporary NUL-terminated buffer, trim a trailing newline, parse command prefixes with `strncmp` and `sscanf`, execute the matching operation, log results with `dev_info`, then free the buffer.
- `command` supports topology manipulation (`add/del vsi`, `add/del relay`, `add/del pvid`), dumps (`switch`, `vsi`, `veb`, `vf`, descriptors, AdminQ, reset stats, port DCB state, debug firmware data), reset triggers (`pfr`, `corer`, `globr`), register read/write, stats clearing, direct AdminQ commands, Flow Director count, LLDP start/stop/MIB/event commands, and NVM reads.
- Descriptor dumps validate VSI type, ring ID, XDP enablement, allocation state, and descriptor index before printing descriptor words.
- `netdev_ops` supports `change_mtu`, `set_rx_mode`, and `napi`; MTU and Rx-mode operations use `rtnl_trylock`, while NAPI scheduling iterates VSI queue vectors directly.
- Exit functions remove debugfs directories recursively.

## Dependencies
- Compiled only under `CONFIG_DEBUG_FS`.
- Includes `<linux/fs.h>`, `<linux/debugfs.h>`, `<linux/if_bridge.h>`, `i40e.h`, and `i40e_virtchnl_pf.h`.
- Uses many internal i40e helpers: VSI/VEB lookup/setup/release, reset paths, AdminQ send/debug/LLDP/NVM helpers, stats reset, Flow Director count, XDP state checks, and descriptor macros.
- Uses kernel debugfs, copy-from-user, allocation, RTNL, RCU, NAPI, and hex-dump APIs.

## Integration Points
- The files appear under debugfs as `<i40e_driver_name>/<pci_name>/command` and `netdev_ops`.
- DCB integration appears in the `dump port` command and LLDP start/stop capability updates under `CONFIG_I40E_DCB`.
- Hardware and firmware integration is broad: raw MMIO register access, AdminQ command injection, NVM reads, LLDP control, and reset requests all go through this file.
- It is a developer/testing interface rather than a normal user ABI, but it can still affect live device state.

## Risks
- The `command` interface can mutate topology, trigger resets, write arbitrary MMIO registers within BAR range, send arbitrary AdminQ descriptors, start/stop LLDP, and read NVM; it is intentionally powerful and should remain permission-restricted.
- Command parsing uses fixed offsets into strings after prefix checks, so prefix ambiguity or short inputs must be handled carefully when adding commands.
- Descriptor dumping uses a shallow `kmemdup` of ring metadata while descriptor memory remains live; concurrent ring teardown or reset could affect safety if call paths are not serialized externally.
- Some operations return the original write count even after internal allocation or command failures, so user-space write success does not imply operation success.
- Debug logging can be very verbose and may expose hardware addresses, descriptors, NVM contents, or configuration details in kernel logs.

## Test/Build Signals
- Build coverage requires `CONFIG_DEBUG_FS` and current i40e internal helper prototypes.
- Runtime smoke tests should create/remove PF debugfs directories, write invalid and valid commands, dump VSI/descriptor/AdminQ state, exercise register bounds checks, and confirm cleanup removes entries.
- Safety-oriented tests should cover reset races, absent VFs/VSIs/XDP rings, failed AdminQ/NVM commands, and RTNL lock contention for `netdev_ops`.
