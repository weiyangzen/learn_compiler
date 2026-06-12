# Research: sources/linux/drivers/ntb/test/ntb_tool.c

## Purpose
This file implements an NTB debugfs tool client. It exposes local and peer NTB operations to user space for manual or scripted testing of links, doorbells, messages, scratchpads, and memory windows.

## Important APIs/data structures
`struct tool_ctx` owns the NTB device, wait queues for link/doorbell/message events, arrays of peer descriptors, local outbound memory windows, inbound messages, inbound scratchpads, and debugfs root. `struct tool_peer` groups per-peer inbound MWs, outbound MW wrappers, outbound messages, outbound scratchpads, and peer debugfs directory. `struct tool_mw`, `struct tool_msg`, and `struct tool_spad` hold per-file operation state.

The file defines many debugfs file operations, including local `port`, `link`, `db`, `db_valid_mask`, `db_mask`, `db_event`, `peer_db`, `peer_db_mask`, `spadN`, `msgN`, `msg_sts`, `msg_inbits`, `msg_outbits`, `msg_mask`, and `msg_event`; each peer directory contains `port`, `link`, `link_event`, `mw_transN`, `peer_mw_transN`, `spadN`, and `msgN`.

## Control flow
Probe allocates context, initializes peer records, initializes memory-window descriptors, scratchpad descriptors, and message descriptors, registers NTB callbacks, and creates debugfs. NTB event callbacks only log and wake the corresponding wait queue.

Users control behavior through debugfs. Writing local `link` enables or disables the NTB link. Doorbell and mask files parse commands of the form `s <bits>` or `c <bits>`. `db_event`, `msg_event`, and peer `link_event` block until the requested state appears. Writing `mw_transN` allocates coherent memory, programs an inbound MW translation, and creates a readable/writable `mwN` file. Writing `peer_mw_transN` programs peer outbound translation, ioremaps the local outbound window, and creates `peer_mwN`.

## Dependencies
The file depends on the NTB operations table, debugfs, DMA coherent allocation, `ioremap_wc()`, user-copy helpers, wait queues, and PCI/NTB device naming.

## Integration points
It registers as an `ntb_client` and binds to any NTB device with enough implemented operations for the requested debugfs file. It is a direct manual integration test for hardware drivers and is especially useful for validating memory-window translation and event notification.

## Risks
The tool deliberately exposes raw NTB operations and can conflict with other clients or corrupt peer-visible windows. Several files call optional NTB ops and return `-EINVAL` if unsupported. Memory-window setup requires DMA address alignment, and peer MW setup maps the full advertised peer resource while the requested translation size may be smaller. Blocking event files can be interrupted and use exact equality for doorbell/message status waits.

## Test/build signals
The module builds under `CONFIG_NTB_TOOL`. Runtime success is visible through `/sys/kernel/debug/ntb_tool/<device>` with local files and `peerN` directories. Practical validation includes toggling `link`, ringing/clearing doorbells, reading/writing scratchpads and messages, creating `mwN`/`peer_mwN`, and exchanging bytes through mapped memory windows.
