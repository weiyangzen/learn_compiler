# Research: sources/linux/drivers/scsi/mvsas/mv_defs.h

## Purpose
Collects shared constants, chip IDs, hardware limits, register bit definitions, protocol flags, status/error bits, and command-table layout offsets for the mvsas driver.

## Important APIs/Data Structures
Defines `enum chip_flavors`, driver sizing constants such as ring sizes, slot sizes, queue depths, reserved slots, and max devices/phys/ports. It also defines broad register bit enums for global control, interrupts, TX/RX ring entries, command headers, PHY events, port device info, SAS/SATA config port registers, command port registers, info/event flags, port types, command table offsets, status buffer offsets, error information records, PCI config bits, open-frame protocols, and response `datapres` values.

## Control Flow
This header has no executable control flow. It defines the symbolic vocabulary used by the common mvsas code and both chip-family implementations.

## Dependencies
The file is self-contained apart from normal C enum handling and inclusion by higher-level mvsas headers. Numeric values must align with Marvell hardware documentation and the command/status formats consumed by firmware/hardware.

## Integration Points
Used throughout mvsas for PCI ID mapping, ring allocation, queue limits, interrupt decoding, PHY state decoding, command header construction, error handling, and SAS/SATA port identification.

## Risks
Many constants are hardware ABI values; a wrong bit mask can break interrupts, DMA, PHY control, or error interpretation. Shared names are used across both 64xx and 94xx code, so changes affect multiple chip families. Queue/ring constants must stay consistent with allocation sizes in `mv_init.c` and descriptor formats in chip files.

## Test/Build Signals
Build all mvsas objects after changes to this header. Runtime tests should validate interrupt mask/status handling, TX/RX ring indexing, command slot limits, PHY event decoding, error info handling, and PCI ID to chip flavor mapping.
