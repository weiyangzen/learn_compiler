# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/pci_hw.h

## Purpose
`pci_hw.h` defines PCI hardware register offsets, queue geometry constants, descriptor sizes, and generated field accessors for WQEs, CQEs, and EQEs used by the `mlxsw` PCI transport.

## Important APIs/Data Structures
- BAR and CIR constants define command register offsets, GO/event/status bits, firmware-ready polling values, reset wait limits, and doorbell layout.
- Queue constants define maximum CQs/EQs, SDQ layout, async queue page count/size, WQE/CQE/EQE sizes, descriptor counts, and scatter/gather entry count.
- `enum mlxsw_pci_cqe_v` distinguishes CQE versions 0, 1, and 2.
- `MLXSW_ITEM*` macros generate accessors for WQE fields, CQE metadata, timestamps, mirror metadata, ownership bits, and EQE command/completion fields.
- Inline helpers normalize CQE-version-specific getters/setters and compose CQE v2 timestamp/congestion fields.

## Control Flow
This header has no standalone runtime loop. Its inline helpers switch on CQE version to read/write the correct field layout and combine split fields such as mirror congestion or UTC timestamp. The generated accessors are used by `pci.c` while filling descriptors and parsing completions.

## Dependencies
It depends on Linux bit operations and `item.h` for field-access macros. It is tightly coupled to `pci.c` queue setup and completion handling.

## Integration Points
`pci.c` uses these definitions for BAR access, CIR command execution, doorbell writes, queue allocation sizing, WQE DMA address/count programming, CQE RX/TX metadata extraction, and EQE interrupt dispatch.

## Risks
Any mismatch between constants and firmware ABI can corrupt DMA queues or decode completions incorrectly. CQE v2 fields add timestamp and mirror/sample metadata; code must select the version negotiated in firmware resources. Descriptor counts are derived from fixed 8-page async queues, so firmware capabilities must match these constants.

## Test/Build Signals
Build catches accessor naming and macro issues. Runtime signals include successful async queue capability validation in `pci.c`, correct TX/RX completion parsing, valid mirror/sample metadata, and no owner-bit stalls on CQ/EQ processing.
