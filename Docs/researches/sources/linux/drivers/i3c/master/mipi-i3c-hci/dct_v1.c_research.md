# Research: sources/linux/drivers/i3c/master/mipi-i3c-hci/dct_v1.c

## Purpose
This file implements reading v1-format Device Characteristics Table entries for the MIPI I3C HCI driver.

## Important APIs/Data Structures
`i3c_hci_dct_get_val()` reads four 32-bit words from a selected DCT entry and decodes `pid`, `dcr`, and `bcr`. The entry is addressed as `hci->DCT_regs + dct_idx * 4 * 4`, matching 16-byte DCT entries.

## Control Flow
The function performs four sequential `readl()` calls, then reconstructs the 48-bit PID from entry words 0 and 1 and extracts DCR/BCR from word 2 using HCI word-mask helpers.

## Dependencies
It depends on Linux bitfield, device, I3C, and MMIO headers, and on `hci.h` plus `dct.h`.

## Integration Points
The v1 DAA implementation calls this after a successful address assignment to report newly discovered device identifiers. Core initialization in `core.c` discovers DCT base, entry count, and entry size before this reader is useful.

## Risks
There is no local validation of `dct_idx`, DCT entry size, or `hci->DCT_regs`. The decoded values are currently not passed into I3C core registration, so the I3C subsystem still has to learn device details separately.

## Test/Build Signals
Build coverage is straightforward C compilation with bitfield helpers. Runtime signals are correct DAA debug logs and lack of MMIO faults when DCT registers are present and sized as expected.
