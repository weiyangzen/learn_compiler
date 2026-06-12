# Research: sources/linux/drivers/net/ethernet/cavium/liquidio/octeon_nic.h

## Purpose

This header defines the LiquidIO NIC-facing command API and inline builders for packet instructions sent from the Linux network stack to Octeon firmware.

## Important APIs/Data Structures

- `struct octnic_ctrl_pkt` carries firmware control commands, optional user-defined data words, queue selection, callback, and returned soft-command status.
- `struct octnic_data_pkt` carries a prepared packet instruction, host buffer context, request type, data size, and IQ number.
- `union octnic_cmd_setup` is the compact input used to build a PCI packet instruction, including queue, gather, timestamp, checksum, tunnel checksum, and data length/gather count.
- `octnet_prepare_pci_cmd_o2()` builds older CN6xxx/O2 packet commands.
- `octnet_prepare_pci_cmd_o3()` builds CN23xx/O3 packet commands with PKI header fields.
- Public APIs include `octnet_send_nic_data_pkt()`, `octnet_send_nic_ctrl_pkt()`, and `octeon_alloc_soft_command_resp()`.

## Control Flow

- The Tx path fills `union octnic_cmd_setup`, calls `octnet_prepare_pci_cmd()`, then sends the resulting `union octeon_instr_64B` in `struct octnic_data_pkt`.
- The builder selects O2 or O3 format based on chip family, fills queue/port/tag/QoS fields, sets gather mode or direct length, and encodes checksum/timestamp flags in `irh->ossp`.
- Control-path callers fill `struct octnic_ctrl_pkt` and submit it through the implementation in `octeon_nic.c`.
- `octnet_iq_is_full()` provides a lightweight backpressure check against IQ pending descriptors.

## Dependencies

- Uses LiquidIO instruction field structures, packet parameter unions, opcode constants, and chip-detection helpers.
- Depends on `struct octeon_device` and configured IQ `txpciq` values for port, pkind, qpg, and control queue selection.
- Integrates with Linux netdev Tx indirectly through LiquidIO packet send code.

## Integration Points

- Packet instruction preparation is the boundary between Linux SKB/gather handling and firmware-visible NIC work items.
- Timestamp and checksum feature bits originate from netdev feature decisions and are encoded here for firmware/hardware processing.
- Queue full checks feed netdev subqueue stop/wake logic.
- Control packet definitions are consumed by ethtool, link, feature, multicast, and device setup operations.

## Risks

- O2 and O3 formats encode similar semantics in different fields; changes must preserve both hardware families.
- `setup->s.iq_no` indexes `oct->instr_queue` directly, so callers must validate queue setup before preparation.
- Gather mode uses a count/pointer interpretation rather than byte length; mismatched `setup->s.u` use can DMA the wrong data.
- RSS/tag/QPG fields are firmware and hardware contract details; changing defaults can affect packet ordering or queue distribution.

## Test/Build Signals

- Build signal: this header requires LiquidIO common opcode and instruction definitions from the include chain.
- Runtime signal: packets transmit with correct checksum offload, TSO/tunnel behavior, and optional timestamp requests.
- Failure signal: IQ full returns, malformed Tx completions, or firmware packet drops point to instruction preparation or queue-selection errors.
