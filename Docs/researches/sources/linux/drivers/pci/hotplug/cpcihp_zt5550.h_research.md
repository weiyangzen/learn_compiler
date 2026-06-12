# Research: sources/linux/drivers/pci/hotplug/cpcihp_zt5550.h

## Purpose

This header defines the ZT5550 CompactPCI host-controller register offsets, interrupt masks, and fixed ENUM# port constants consumed by `cpcihp_zt5550.c`. It is a hardware-definition header rather than a shared software interface.

## Important APIs/Data Structures

- Direct CSR offsets include `CSR_HCINDEX`, `CSR_HCDATA`, `CSR_INTSTAT`, `CSR_INTMASK`, timer command/count registers, and the register pair used for indexed accesses.
- Direct interrupt masks include `CNT0_INT_MASK`, `CNT1_INT_MASK`, `ENUM_INT_MASK`, and `ALL_DIRECT_INTS_MASK`.
- Indexed register identifiers include host control, status, command, arbitration, isolation, fault, watchdog, diagnostic, and serial communication registers.
- Indexed interrupt masks include `SERIAL_INT_MASK`, `FAULT_INT_MASK`, `HCF_INT_MASK`, and `ALL_INDEXED_INTS_MASK`.
- `ENUM_PORT` and `ENUM_MASK` describe the digital I/O port and bit used to observe CompactPCI ENUM#.

## Control Flow

The header has no executable control flow. Its constants drive `cpcihp_zt5550.c` setup: probe maps the controller BAR, adds direct offsets to the MMIO base, writes `HC_INT_MASK_REG` via the indexed register pair, writes `ALL_DIRECT_INTS_MASK` into `CSR_INTMASK`, and later clears or sets `ENUM_INT_MASK` to enable or disable ENUM# interrupts.

## Dependencies

- Depends only on C preprocessor include guards and kernel integer types supplied by the including source file.
- The numerical values are coupled to the ZT5550 hardware programming model and to the fixed platform I/O port layout.

## Integration Points

- `cpcihp_zt5550.c` uses every active category here: direct CSR offsets for MMIO pointer setup, interrupt masks for enable/disable, indexed register IDs for masking host-control interrupts, and `ENUM_PORT`/`ENUM_MASK` for polling.
- The generic CompactPCI hotplug core indirectly depends on these constants through the controller callbacks implemented by the ZT5550 source file.

## Risks

- Wrong offsets or masks would cause writes to unrelated hardware registers, so the constants are safety-critical despite being simple definitions.
- `ENUM_PORT` is a fixed legacy I/O port; systems with a different routing of ENUM# cannot be described through this header.
- The header does not encode register widths, so callers must know which offsets are byte, word, or wider accesses.

## Test/Build Signals

- Build signal: this header must compile when included by `cpcihp_zt5550.c` and should not require independent include ordering.
- Runtime signal: successful masking/unmasking of `ENUM_INT_MASK` and correct `ENUM_PORT` reads are the practical validation of the definitions.
- Failure signal: inability to detect ENUM# changes, spurious ZT5550 interrupts, or failed controller initialization can indicate stale or incorrect register constants.
