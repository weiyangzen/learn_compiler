# Research: sources/linux/drivers/net/ethernet/qlogic/netxen/netxen_nic.h

## Purpose
- Provides the central NetXen NIC driver contract: versioning, descriptor layouts, ring/context structures, firmware command structures, adapter state, hardware capability constants, and cross-file function prototypes.
- Acts as the shared interface between main driver, hardware access, initialization, context creation, ethtool, firmware, and minidump code.

## Important APIs/Data Structures
- Version and firmware image definitions include `NETXEN_NIC_LINUX_VERSIONID`, flash layout constants, board types, and ROM image names.
- Descriptor structures include `struct cmd_desc_type0`, `struct rcv_desc`, `struct status_desc`, and status-field extraction macros.
- Queue/context structures include `struct netxen_ring_ctx`, `struct nx_host_rds_ring`, `struct nx_host_sds_ring`, `struct nx_host_tx_ring`, and `struct netxen_recv_context`.
- `struct netxen_adapter` is the main per-device state object, containing hardware context, netdev/pci pointers, rings, stats, operations callbacks, firmware state, coalescing, and minidump state.
- Firmware command structures include `_cdrp_cmd`, `netxen_cmd_args`, host/card RX/TX context request/response structures, and H2C/C2H opcode constants.
- Helper macros cover CRB access (`NXRD32`, `NXWR32`, `NXRDIO`, `NXWRIO`), firmware/API locks, ring sizing, TX availability, board-name lookup, and status decoding.

## Control Flow
- Source files include this header to allocate rings, program descriptors, issue firmware context commands, report ethtool stats, and manage reset/minidump state.
- The adapter callback table selects hardware-specific implementations for MAC, MTU, promiscuous mode, PHY, port, CRB, PCI memory, and IO operations.
- Context and ring structures are populated during hardware resource allocation, then consumed by data-path, interrupt, and firmware command code.

## Dependencies
- Includes Linux module, PCI, netdevice, ethtool, MII, firmware, timer, vmalloc, IO, and byteorder headers.
- Depends on `netxen_nic_hdr.h` for low-level register definitions and `netxen_nic_hw.h` for hardware helper macros.
- Function prototypes reference implementation files outside this header, including init, main, hardware, context, ethtool, and minidump code.

## Integration Points
- Included by `netxen_nic_ctx.c` for firmware context creation and hardware-resource allocation.
- Included by `netxen_nic_ethtool.c` for adapter stats, register constants, ring limits, WOL, coalescing, and dump support.
- Provides the exported `netxen_nic_ethtool_ops` declaration for main netdev registration.
- Encodes firmware ABI details used by both driver-to-firmware commands and firmware-to-driver messages.

## Risks
- This header is large and highly coupled; changing a structure field can affect many driver subsystems.
- Descriptor and firmware request/response layouts are hardware ABI, so alignment, endian annotations, and field widths must not drift.
- Many constants distinguish P2/P3 hardware revisions; incorrect revision gating can program wrong registers or capabilities.
- Inline board-name lookup uses `strcpy()` into caller-provided storage, so callers must provide a buffer sized for `NETXEN_MAX_SHORT_NAME`.

## Test/Build Signals
- Build signal is successful compilation of all NetXen objects against this shared contract.
- ABI-sensitive runtime signals include successful firmware context creation, TX/RX ring operation, ethtool reporting, and firmware dump capture.
- Regression tests should cover P2 and P3 paths, 1G and 10G boards, jumbo/LRO descriptor sizing, firmware command failure handling, and minidump setup.
