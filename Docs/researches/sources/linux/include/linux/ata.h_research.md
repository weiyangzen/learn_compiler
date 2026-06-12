# Research: sources/linux/include/linux/ata.h

## Purpose
This header is the central libata protocol definition file for ATA, ATAPI, SATA, PMP, Identify-device words, command opcodes, register bits, and inline feature-detection helpers.

## Important APIs and Data Structures
The large enum defines transfer limits, Identify word indices, mode masks for PIO/SWDMA/MWDMA/UDMA, PRD and DMA register constants, taskfile bits, ATA/ATAPI command opcodes, NCQ/ZAC/log subcommands, SET FEATURES values, SMART values, SATA port multiplier registers, cable types, SCR registers, and SError bits. `enum ata_prot_flags` encodes PIO/DMA/NCQ/ATAPI protocol classes. `enum ata_ioctls` names legacy HDIO ioctl values. `struct ata_bmdma_prd` models bus-master DMA PRD entries. Inline helpers inspect Identify data for LBA, DMA, NCQ, cache, flush, LBA48, HPA, sector size/alignment, SCT, ATA version, SATA, TPM/trusted, unload, WWN, form factor, rotation, trim, CFA, SSD, zoned capability, IORDY, cable type, ATAPI packet details, status OK, and LBA28/LBA48 range validity. SATA PMP helper macros extract GSCR vendor/device/revision/port counts.

## Control Flow
Most runtime flow is simple inline feature gating over Identify words. Many helpers first validate word validity bit patterns such as `0x4000` before trusting feature bits, then return booleans or decoded numeric values. Address-range helpers validate block and count against protocol limits. No hardware I/O occurs in this header; callers use constants and helpers when building commands or interpreting device data.

## Dependencies
It includes `linux/bits.h`, `linux/string.h`, and `linux/types.h`. It relies on little-endian integer types for PRD layout and kernel bit helpers such as `BIT()`.

## Integration Points
libata core, ATA low-level drivers, SCSI translation, block device setup, power management, NCQ, zoned ATA, SMART, security/trusted commands, port-multiplier support, and ATAPI handling all consume these definitions. The Identify helpers are especially important during device probe and capability negotiation.

## Risks
The constants mirror hardware specifications; incorrect use can issue destructive commands such as security erase, sanitize, write uncorr, or ZAC management. Identify words can contain reserved or invalid values, so callers should use the guarded helpers rather than raw bits. Some helper comments encode historical quirks, such as word-validity coverage and legacy ATA version ambiguity. LBA helpers assume nonzero block counts where subtraction occurs.

## Test and Build Signals
Build signals are broad because libata and many drivers include this header. Runtime validation includes ATA/ATAPI probe logs, correct capacity and sector-size reporting, DMA/PIO mode negotiation, NCQ feature enablement, trim/zoned behavior, cache/flush handling, SMART/security commands, PMP enumeration, and regression tests with Identify-data fixtures.
