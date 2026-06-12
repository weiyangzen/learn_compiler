# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb/cpl5_cmd.h

## Purpose
This header defines Chelsio Protocol Layer 5 command opcodes, errors, helper macros, and packed command/reply structures used by the T1 `cxgb` driver and related offload paths. It is a wire/hardware-format contract for connection management, TCB access, packet TX/RX, L2 table, source MAC table, route table, and MSS-change messages.

## Important APIs/Data Structures
- `enum CPL_opcode` assigns opcode numbers for passive/active open, close, abort, TCB access, parameter commands, RX/TX data, RX/TX packets, L2T/SMT/RTE operations, ARP miss, migration, errors, and internal MSS changes.
- `enum CPL_error` lists hardware/firmware error status values such as TCAM parity/full, connection reset/exist, ARP miss, bad SYN, timeouts, abort failure, and general error.
- Policy/mode enums define connection policy, ULP mode, passive-open accept/reject, abort behavior, and TX packet LSO Ethernet type.
- `union opcode_tid` and macros `V_OPCODE`, `G_OPCODE`, `G_TID`, `MK_OPCODE_TID`, `OPCODE_TID`, and `GET_TID` encode/decode the opcode plus 24-bit TID field.
- `struct tcp_options` captures negotiated TCP option metadata.
- Command structures cover connection setup/teardown, TCB get/set, parameter reads, TX/RX data, DDP, packet TX/RX, L2T writes/reads, SMT writes/reads, route table writes/reads/deletes, and MSS changes.

## Control Flow
This file has no executable control flow. Driver code constructs these structures in DMA or command queues, writes opcode/TID fields in network byte order, and receives replies or packet metadata using the same layouts. Consumers use the opcode macros to dispatch messages and `GET_TID` to extract connection identifiers.

## Dependencies
- `<asm/byteorder.h>` and the `__LITTLE_ENDIAN_BITFIELD` or `__BIG_ENDIAN_BITFIELD` definitions are required for bitfield layout selection.
- Linux byte-order helpers are expected by users of macros such as `ntohl`, and several fields use big-endian types such as `__be16` and `__be32`.
- The T1 driver objects in the `cxgb` build are expected to include this header when forming CPL messages.

## Integration Points
- SGE/TX code uses `struct cpl_tx_pkt` and `struct cpl_tx_pkt_lso` for Ethernet packet and large-send offload commands.
- RX code uses `struct cpl_rx_pkt`, RX data structures, opcode extraction, checksum/VLAN metadata, and status fields.
- Offload or control-plane code uses open/close/abort, TCB, L2T, SMT, RTE, and parameter command structures.
- `NUM_CPL_CMDS` describes the dispatch table size expected by CPL opcode handlers.

## Risks
- All structures are hardware/wire ABI layouts; bitfield order, field widths, and byte order must not be changed casually.
- The header explicitly errors out if endian bitfield definitions are missing, so architecture header compatibility is required.
- Several command structures contain reserved bytes to preserve alignment and protocol layout; removing them would corrupt messages.
- Opcode/TID macros assume a 24-bit TID and opcode in the top byte; changing this breaks dispatch and connection lookup.

## Test/Build Signals
- Compile coverage should include T1 driver source files that build TX/RX and CPL control messages on the target endian configuration.
- Runtime validation should include normal packet TX/RX metadata handling, LSO command generation, CPL opcode dispatch, TID extraction, and any offload/control-plane paths that issue open, close, abort, L2T, SMT, RTE, or TCB commands.
