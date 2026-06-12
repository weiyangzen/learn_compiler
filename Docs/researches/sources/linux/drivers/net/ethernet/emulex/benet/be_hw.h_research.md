# Research: sources/linux/drivers/net/ethernet/emulex/benet/be_hw.h

## Purpose

`be_hw.h` defines low-level hardware register offsets, doorbell bit layouts, reset/POST/status constants, PCI configuration offsets, queue doorbell encodings, and packet descriptor formats for the benet driver. It is the hardware-facing companion to the firmware-command ABI in `be_cmds.h`.

The file contains no executable functions; its purpose is to keep silicon-defined register and descriptor layouts in one place for command, queue, interrupt, TX, and RX code.

## Important APIs/Data Structures

- Mailbox register definitions: `MPU_MAILBOX_DB_OFFSET`, `MPU_MAILBOX_DB_RDY_MASK`, and `MPU_MAILBOX_DB_HI_MASK` define the two-write firmware mailbox doorbell protocol used by command code.
- POST/reset/SLIPORT definitions: semaphore offsets, POST stage masks and values, soft-reset masks, Lancer `SLIPORT_STATUS_*`, `SLIPORT_CONTROL_OFFSET`, `PHYSDEV_CONTROL_OFFSET`, and physical-device control masks.
- PCI config and capability constants: memory BAR interrupt-control offset/mask, power-management WOL offset/mask, online-control offsets, UE status/mask offsets, SLI interface fields, and function capability bits.
- Doorbell definitions: EQ/CQ/TX/RQ/MCC offsets, ring ID masks, extended ID masks, popped/posted count shifts, rearm bits, clear/event bits, and R2I delay encodings.
- Queue and packet descriptors: `struct be_eq_entry`, `struct be_eth_wrb`, `struct be_eth_hdr_wrb`, `struct be_eth_tx_compl`, `struct be_eth_rx_d`, `struct be_eth_rx_compl`, and pseudo-AMAP TX/RX completion layouts.
- Completion status constants: BE and Lancer TX completion error codes for header parse, DMA, spoof/ACL, LSO, QinQ, SGE, parity, and related failures.
- RX completion layouts are split by generation: legacy BE2/BE3 `amap_eth_rx_compl_v0` and native BE3/Skyhawk-style `amap_eth_rx_compl_v1`.

## Control Flow

Register constants shape control flow in other driver files. Mailbox command flow writes the high DMA address with `MPU_MAILBOX_DB_HI_MASK`, waits for ready, writes the low DMA address, then waits for command completion. MCC, TX, RX, CQ, and EQ paths build doorbell words from ring IDs and posted/popped counts, then write to the offsets defined here.

Initialization and error-recovery flow reads POST stages and SLIPORT status bits to decide whether firmware is ready, recovering, dumping, or in error. Lancer physical-device control flow writes reset and diagnostic-dump masks, then waits until the in-progress bit clears.

TX flow uses `struct be_eth_wrb` for fragment descriptors and `struct be_eth_hdr_wrb` for header/control metadata. TX completion processing decodes `struct be_eth_tx_compl` fields and maps status constants to driver counters.

RX flow posts `struct be_eth_rx_d` descriptors and decodes `struct be_eth_rx_compl` dwords through AMAP layouts. The version-specific pseudo-layouts determine where packet size, VLAN tag, RSS hash, checksum flags, fragment index/count, port, tunnel, and valid bits are extracted.

## Dependencies

- Linux integer/endian types and macros: `u32`, `__le32`, `BIT()`, and `__packed`.
- Driver AMAP macros elsewhere depend on the pseudo-AMAP structures in this file, where each hardware bit is represented as a byte to calculate offsets and masks.
- `be_cmds.c` uses mailbox, POST, SLIPORT, physical-device-control, and MCC doorbell constants.
- TX/RX/interrupt queue code outside the listed files uses descriptor and doorbell definitions to post work, arm queues, and consume completions.
- Chip-family conditionals in other files choose between BE, Lancer, and Skyhawk interpretations of some constants and descriptor versions.

## Integration Points

- Firmware-command transport integrates through mailbox doorbell and POST/SLIPORT readiness constants.
- Queue creation and runtime queue service integrate through EQ/CQ/TX/RQ/MCC doorbell fields and event/completion entry definitions.
- Packet data path integrates through TX WRB, TX header WRB, TX completion, RX descriptor, and RX completion layouts.
- Hardware error recovery and dump support integrate through SLIPORT status/control and physical-device control masks.
- PCI power, interrupt enable, online, UE, and SLI interface handling elsewhere in the driver use the PCI config offsets and bit masks defined here.

## Risks

- These constants are silicon ABI. Wrong offsets, masks, or shifts can cause missed interrupts, corrupted queues, invalid DMA descriptors, failed resets, or broken firmware commands.
- Pseudo-AMAP structures are not memory layouts to instantiate for hardware I/O; they are offset descriptions for macros. Treating them as ordinary bitfields would be incorrect.
- Doorbell fields pack IDs and counts into specific bit ranges. Queue IDs that exceed masks, incorrect extended-ID placement, or missing memory barriers before doorbells can corrupt producer/consumer synchronization.
- Descriptor layouts mix host-endian and little-endian fields; data-path code must convert consistently when reading or writing hardware-owned records.
- Version-specific RX completion formats require chip/mode-aware decoding. Using the v0 layout for native mode, or vice versa, will misinterpret packet metadata.

## Test/Build Signals

- Build coverage catches missing type definitions and macro references but cannot prove register correctness.
- Runtime validation signals include successful firmware mailbox commands, interrupt delivery, EQ/CQ rearming, TX/RX queue operation, valid completions, RSS/VLAN/checksum metadata correctness, and reset/dump behavior.
- Data-path counters and ethtool stats can reveal descriptor decoding mistakes, such as checksum-error spikes, TX parse/DMA error counters, missing RX completions, or invalid VLAN/RSS reporting.
- Hardware-family testing is necessary because BE2/BE3, Lancer, and Skyhawk paths use different readiness registers, descriptor versions, and command/register semantics.
