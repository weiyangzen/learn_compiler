# Research: sources/linux/drivers/net/ethernet/cavium/liquidio/liquidio_common.h

## Purpose
`liquidio_common.h` is the shared host/firmware ABI header for LiquidIO. It defines driver versioning, opcodes, firmware application identifiers, packet and command headers, queue descriptors, link and interface configuration records, statistics, representor requests, and endian-sensitive bitfield layouts used by PF, VF, and core firmware communication.

## Important APIs/Data Structures
- Version and opcode constants: `LIQUIDIO_BASE_VERSION`, `OPCODE_CORE`, `OPCODE_NIC`, `OPCODE_SUBCODE()`, `OPCODE_NIC_*`, and firmware capability flags.
- Ring helpers: `incr_index()` and `struct octeon_sg_entry` with `add_sg_size()` for scatter/gather entries.
- Command ABI: `union octnet_cmd`, `struct octeon_instr_ih2`, `struct octeon_instr_ih3`, `struct octeon_instr_pki_ih3`, `struct octeon_instr_irh`, and `struct octeon_instr_rdp`.
- Receive ABI: `union octeon_rh`, including generic, data-header, core-init, and NIC-info interpretations.
- Link/interface ABI: `union oct_link_status`, `union oct_txpciq`, `union oct_rxpciq`, `struct oct_link_info`, and `struct liquidio_if_cfg_info`.
- Stats ABI: `struct nic_rx_stats`, `struct nic_tx_stats`, and `struct oct_link_stats`.
- VF representor ABI: `struct lio_vf_rep_stats`, `enum lio_vf_rep_req_type`, `struct lio_vf_rep_req`, and `struct lio_vf_rep_resp`.

## Control Flow
This header does not implement driver flow, but its inline helpers participate in hot paths. `incr_index()` advances circular queue indices in IQ/DROQ code. `add_sg_size()` places fragment sizes into endian-specific scatter/gather slots. `opcode_slow_path()` determines whether a receive header is ordinary network data or should be routed through the dispatch table.

## Dependencies
- Includes `octeon_config.h` for queue limits and configuration structure definitions.
- Expects Linux integer/endian types and bitfield-endian macros from kernel headers included by users.
- Used throughout LiquidIO sources for compile-time constants and binary layouts shared with firmware.

## Integration Points
- `lio_vf_main.c` uses opcodes, net commands, link status, IF config, queue identifiers, checksumming flags, and stats structures.
- `lio_vf_rep.c` uses representor opcodes, request/response records, stats, and tag types.
- `octeon_droq.c` interprets `union octeon_rh`, slow-path decisions, buffer header lengths, and ring index helpers.
- `octeon_device.c` consumes core-init headers, app identifiers, board setup, queue config, and capability fields.
- `octeon_console.c` uses version constants indirectly during firmware compatibility checks.

## Risks
- The bitfield structures are firmware ABI. Changing field order, type width, packing, or endian guards can break host/firmware communication.
- Several constants encode maximum queues, frame sizes, and opcode values that are assumed across multiple modules; partial updates can produce silent data corruption.
- `opcode_slow_path()` is central to receive routing; a new firmware data opcode must be reflected here or it will be dispatched incorrectly.
- Duplicate macro definitions such as `OCTNET_CMD_WRITE_SA` are benign but can mask future edits.

## Test/Build Signals
- Build all PF/VF LiquidIO objects after any change to catch layout users and missing constants.
- ABI-sensitive changes need firmware interoperability tests: IF config, normal RX/TX, slow-path NIC info, stats, representor requests, checksum flags, VLAN fields, and timestamp fields.
- Static checks should pay attention to endian variants on both little-endian and big-endian builds.
