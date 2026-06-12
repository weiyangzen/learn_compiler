# Research: sources/linux/drivers/net/ethernet/freescale/enetc/enetc_hw.h

## Purpose
This header defines ENETC hardware register offsets, bit fields, descriptor layouts, command descriptor payloads, revision IDs, device IDs, and register accessor helpers. It is the low-level contract used by PF, VF, MDIO, QoS, ethtool, command ring, and PTP-related code.

## Important APIs and Data Structures
- `struct enetc_hw` stores SI, port, and global register mappings.
- Register access macros include `enetc_rd()`, `enetc_wr()`, `enetc_port_rd()`, `enetc_port_wr()`, `enetc_global_rd()`, BDR accessors, and MDIO-specific accessors.
- `union enetc_tx_bd` and `union enetc_rx_bd` define TX/RX descriptor formats including extension/writeback layouts.
- `struct enetc_cbd` and related command payload structs model control BD commands for RSS, RFS, taprio GCL, stream identity/filter/gate, and flow meter programming.
- Message-passing structs/enums define VSI-to-PSI MAC-management commands and statuses.
- Inline helpers load primary MAC addresses, enable VLAN parsing on BDRs, set TX BDR priority, convert cycles/usecs, and encode TX start times.

## Control Flow
This header has no probe/runtime control flow by itself, but its inline accessors impose the access sequencing used by all consumers. General register access wraps reads/writes in the MDIO erratum lock when the static key is enabled. MDIO register access takes a write lock, while non-MDIO access takes a read lock, preventing corrupt concurrent MDIO transactions.

Descriptor helpers are consumed by datapath and command-ring users. Command payload structures define how higher-level code fills DMA-backed descriptor data before calling `enetc_send_cmd()`.

## Dependencies
- Includes Linux bit operations and assumes ENETC core headers include networking/endian helpers where needed.
- Declares external `enetc_mdio_lock` and static key `enetc_has_err050089`, defined in MDIO-related files.
- Hardware constants are shared by all listed ENETC source files.

## Integration Points
- PF/VF probe code uses device IDs and BAR constants.
- `enetc_cbdr.c`, `enetc_qos.c`, and `enetc_ethtool.c` use command descriptor structs and classes.
- `enetc_mdio.c` and `enetc_pci_mdio.c` use the MDIO-safe port accessors and erratum lock.
- PF/ENETC4 PF code uses register definitions for SI allocation, MAC mode, VLAN filtering, pause, QBU, and RSS.

## Risks
- Register offset or bit-field mistakes propagate across the entire driver and can cause silent hardware misconfiguration.
- The MDIO erratum lock relies on all register users choosing the correct accessor family; direct raw accesses bypass it.
- Several descriptor unions overlay fields for different hardware revisions, so consumers must use the right layout for rev1 versus ENETC4.
- 64-bit counter reads have a 32-bit fallback loop; incorrect ordering would produce torn stats.

## Test and Build Signals
- Compile-time coverage is broad because most ENETC files include this header.
- Hardware smoke tests should verify register access on systems with and without ERR050089 enabled, descriptor layout behavior for TX/RX, command descriptor programming, MAC address loading, RSS key registers, and QBU/MM registers.
- Static analysis should watch endian annotations, packed/union overlays, raw access exceptions, and bit-mask width changes.
