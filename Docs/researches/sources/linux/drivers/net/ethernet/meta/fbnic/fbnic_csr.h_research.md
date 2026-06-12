# Research: sources/linux/drivers/net/ethernet/meta/fbnic/fbnic_csr.h

## Purpose
`fbnic_csr.h` is the register and descriptor contract for the Meta fbnic Ethernet driver. It centralizes PCI device IDs, minimum firmware versions, descriptor bit layouts, interrupt registers, queue register offsets, parser/classifier tables, MAC/PCS/FEC counters, PCIe statistics registers, mailbox CSRs, and helper masks used by the rest of the driver.

## Important APIs/Data Structures
- `CSR_BIT`, `CSR_GENMASK`, `DESC_BIT`, and `DESC_GENMASK` wrap Linux bit helpers for 32-bit register fields and 64-bit descriptor fields.
- `FW_VER_CODE`, `MIN_FW_VER_CODE`, `MIN_FW_VER_CODE_LOG`, and `MIN_FW_VER_CODE_HIST` encode firmware compatibility gates.
- Transmit descriptor fields cover work descriptors (`FBNIC_TWD_*`) and completions (`FBNIC_TCD_*`) including L2/L3/L4 metadata, checksum/LSO/timestamp flags, destination flags, status, and done bits.
- Receive descriptor fields cover buffer descriptors (`FBNIC_BD_*`) and completion descriptors (`FBNIC_RCD_*`) including address, fragment, optional metadata, checksum, parser errors, truncation, ECN, and RSS hash fields.
- CSR sections are bounded by `FBNIC_CSR_START_*` and `FBNIC_CSR_END_*` delimiters for interrupt, queue manager, TCE, TMI, PTP, RXB, RPC, MAC/PCS/FEC, PCIe/PUL, and per-queue register windows.
- Parser/classifier definitions include action table, RSS key/table sizing, TCAM layouts, MACDA/IP TCAM register macros, and action destinations.

## Control Flow
This header has no runtime flow, but its definitions drive runtime decoding and programming across the driver. Queue setup and interrupt code write `FBNIC_INTR_*`, `FBNIC_INTR_CQ_*`, and `FBNIC_QUEUE_*`; Tx/Rx paths encode and decode `FBNIC_TWD_*`, `FBNIC_TCD_*`, `FBNIC_BD_*`, and `FBNIC_RCD_*`; stats readers use MAC/RXB/RPC/TMI/TCE/PUL counter registers; ethtool and debugfs use the same masks to present driver state.

## Dependencies
- Linux bitfield infrastructure via `<linux/bitops.h>` and call sites using `FIELD_GET`/`FIELD_PREP`.
- A forward declaration of `struct fbnic_dev`, with register accessors supplied by driver headers outside this file.
- Constants here are consumed by the listed fbnic files for firmware compatibility, mailbox readiness, debug formatting, statistics, IRQ routing, and ethtool RSS/classifier support.

## Integration Points
- `fbnic_fw.c` uses mailbox descriptor, firmware version, PUL DMA, and minimum firmware macros.
- `fbnic_irq.c` uses interrupt status/mask/set/clear and MSI-X control register macros.
- `fbnic_hw_stats.c` maps stat structures to TMI, TCE, RPC, RXB, PCS/RSFEC, MAC, PUL, and queue counter registers.
- `fbnic_ethtool.c` uses RSS, action table, TCAM, queue, interrupt coalescing, and hash-option definitions.
- `fbnic_debugfs.c` decodes descriptors and hardware head/tail registers with the masks defined here.

## Risks
- The file is a hardware ABI; incorrect masks, offsets, counts, or stride values can silently corrupt queues, mailbox DMA, stats, or TCAM programming.
- Descriptor layouts depend on page size for buffer fragment handling; `FBNIC_BD_FRAG_*` changes affect Rx buffer ownership and debug output.
- Firmware version gates directly control feature availability, especially logs and historical log requests.
- There are duplicate-looking definitions such as `FBNIC_PTP_MONO_PTP_CTR_LO`; generated or manually maintained register headers need review for accidental collisions.

## Test/Build Signals
- Build coverage comes from all fbnic objects including this header; mismatched names usually fail compilation in Tx/Rx, firmware, stats, IRQ, debugfs, or ethtool code.
- Runtime signals include successful mailbox negotiation, MSI-X self-test, ethtool register dump/test, stable stats deltas, functioning RSS/classifier rules, and debugfs descriptor decoding.
- Hardware or emulation validation is required because most values encode device-specific register ABI rather than pure software behavior.
