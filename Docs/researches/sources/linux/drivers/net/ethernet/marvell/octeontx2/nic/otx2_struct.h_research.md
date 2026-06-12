# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/nic/otx2_struct.h

## Purpose
`otx2_struct.h` defines the OcteonTX2 NIX hardware descriptor contract used by the NIC datapath. It is a packed bitfield map for receive CQEs, transmit CQEs, send queue entries, subdescriptors, completion statuses, and interrupt/error encodings.

## Important APIs/Data Structures
The central data structures are `nix_cqe_hdr_s`, `nix_rx_parse_s`, `nix_rx_sg_s`, `nix_cqe_rx_s`, `nix_cqe_tx_s`, `nix_sqe_hdr_s`, `nix_sqe_ext_s`, `nix_sqe_sg_s`, and `nix_sqe_mem_s`. Enumerations such as `nix_xqe_type`, `nix_subdc`, `nix_sendl3type`, `nix_sendl4type`, `nix_sendmemalg`, `nix_sqoperr_e`, `nix_mnqerr_e`, and `nix_snd_status_e` give symbolic names to hardware values.

## Control Flow
This header has no executable control flow. Runtime flow is driven by other NIC files interpreting CQE fields, building SQE subdescriptors, and checking status/interrupt bits defined here.

## Dependencies
The file depends on kernel integer and bit macros made available through including translation units. It is consumed by TX/RX, XDP/XSK, QoS SQ, and traffic-control code that casts DMA-backed descriptors to these structures.

## Integration Points
`otx2_txrx.c` reads `nix_cqe_rx_s` and `nix_cqe_tx_s`, builds `nix_sqe_hdr_s`, `nix_sqe_ext_s`, `nix_sqe_sg_s`, and `nix_sqe_mem_s`, and checks `NIX_XQE_TYPE_*`. `otx2_xsk.c` and `qos_sq.c` also build send descriptors and disable queue contexts through NIX/NPA mailbox structures that rely on these encodings.

## Risks
The structures use C bitfields to match hardware layout, so endian assumptions and compiler layout compatibility are critical. Any mismatch in field width, enum value, or subdescriptor ordering can corrupt packets or cause hardware faults. Status values must remain synchronized with firmware/hardware definitions.

## Test/Build Signals
Build coverage comes from compiling the OcteonTX2 NIC driver files that include this header. Runtime signals include successful RX/TX completion processing, no NIX CQ/SQ error interrupts, valid checksum/VLAN/PTP behavior, and no send completion statuses other than `NIX_SND_STATUS_GOOD`.
