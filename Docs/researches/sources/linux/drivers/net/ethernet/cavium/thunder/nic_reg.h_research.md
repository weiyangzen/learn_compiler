# Research: sources/linux/drivers/net/ethernet/cavium/thunder/nic_reg.h

## Purpose

This header defines Cavium Thunder NIC PF/VF register offsets, register-count constants for ethtool dumps, mailbox register locations, queue register layouts, and the PKIND configuration bitfield.

## Important APIs/Data Structures

- `NIC_PF_*` constants cover PF global config/status, interrupts, mailbox, parser/tunnel definitions, PKIND, ECC/BIST, MCAM, CPI/MPI/RSSI, LMAC, channel, scheduler, VF stats, and qset registers.
- `NIC_VF_*` constants cover VF config, mailbox, interrupts, RSS, stats, queue, completion, send, and receive-buffer descriptor ring registers.
- MSI-X offset constants describe PF and VF vector tables and pending-bit arrays.
- Shift constants encode queue number, queue-set ID, VF number, and MSI-X vector index into register addresses.
- `struct pkind_cfg` models the port-kind configuration register with min/max frame size, length-error enable, receive-header mode, and header skip length.

## Control Flow

- PF code composes register addresses by ORing base offsets with shifted VF/qset/queue indexes, then writes configuration from mailbox requests.
- VF ethtool code uses the VF register constants to dump a stable register snapshot.
- PKIND configuration is initialized by PF hardware setup and later adjusted when timestamp headers are enabled or disabled.

## Dependencies

- Requires Linux integer types and endian bitfield macros through included kernel headers.
- Consumed by `nic_main.c`, `nicvf_ethtool.c`, and VF queue/main implementation files.
- Register meanings depend on Thunder NIC hardware documentation and BGX/queue header constants.

## Integration Points

- PF/VF mailbox locations in this header are the hardware backing for `union nic_mbx` exchanges.
- Queue register offsets are shared by VF queue management and ethtool register dumps.
- Tunnel parse constants are programmed by PF when enabling Geneve, NVGRE, and VXLAN parsing for VFs.
- `NIC_PF_REG_COUNT` and `NIC_VF_REG_COUNT` bound user-visible ethtool register dump sizes.

## Risks

- Register address composition uses bitwise OR with shifted indexes; base offsets must reserve those bit ranges exactly.
- `struct pkind_cfg` is endian-bitfield-sensitive and is cast to/from `u64`; layout changes must preserve hardware bit positions.
- Incorrect register-count constants can truncate ethtool dumps or overrun caller-provided buffers.
- Constants represent multiple silicon generations, and some registers are unavailable or unsafe on specific revisions.

## Test/Build Signals

- Build signal: all Thunder PF/VF files should compile using these constants without duplicate or missing register names.
- Runtime signal: successful PF mailbox programming and VF ethtool `--register-dump` reads validate address definitions.
- Failure signal: bus errors during register dump, mailbox failure, or malformed PKIND behavior suggests an incorrect offset or silicon gating issue.
