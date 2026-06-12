# Research: sources/linux/drivers/net/ethernet/ti/icssm/icssm_switch.h

## Purpose
`icssm_switch.h` is the firmware memory-map and descriptor-format definition header for ICSSM EMAC and switch operation. It defines queue sizes, buffer descriptor bits, DRAM/shared-RAM offsets, OCMC buffer offsets, and FDB table offsets.

## Important APIs/Data Structures
- Queue sizing macros define four traffic queues for host and physical ports, descriptor size, block size, and collision queue size.
- Buffer descriptor bit masks and shifts define lookup success, flood, shadow, timestamp, port, length, broadcast, and error fields consumed by descriptor parsing.
- EMAC and switch DRAM offsets define statistics, storm prevention, PHY speed, port status, MAC address, RX interrupt status, port control, queue descriptors, queue context tables, promiscuous mode, and time-triggered send areas.
- Shared RAM and OCMC macros compute descriptor pools and buffer pool offsets for host and physical ports.
- FDB macros define shared-RAM table location, index/MAC table sizes, STP config offsets, flood flags, and lock offsets.

## Control Flow
There is no executable flow. The macros are consumed by initialization code that writes firmware-visible queue tables and by runtime TX/RX code that reads/writes buffer descriptors. Descriptor bit macros are used by `icssm_parse_packet_info` and TX descriptor creation.

## Dependencies
Requires Linux bit macros such as `BIT()` and `GENMASK()` from including contexts. It references FDB struct sizes such as `struct fdb_index_tbl_entry`, `struct fdb_mac_tbl_entry`, and `struct fdb_stp_config`, so include order with `icssm_prueth_fdb_tbl.h` matters.

## Integration Points
This header is a direct integration contract with PRU firmware. `icssm_prueth.c` uses EMAC queue, descriptor, MII/port, multicast/promiscuous, and OCMC offsets. `icssm_prueth_switch.c` uses switch queue, RX/TX context, and FDB offsets. `icssm_prueth_fdb_tbl.h` relies on the table sizes defined here.

## Risks
Most values are not discoverable from hardware at runtime; source and firmware must remain synchronized. Arithmetic offset chains make accidental changes hard to review because many later addresses shift. Some descriptor comment bit ranges overlap historically with named flags, so consumers must follow masks rather than prose alone. Increasing frame, queue, or FDB sizes can exceed fixed OCMC/shared-RAM budgets.

## Test/Build Signals
Compile signals include macro availability and include-order correctness. Runtime signals include valid RX/TX ring behavior, no descriptor pointer stalls, correct max frame filtering, working switch FDB/STP state, and no OCMC or shared-RAM corruption under traffic.
