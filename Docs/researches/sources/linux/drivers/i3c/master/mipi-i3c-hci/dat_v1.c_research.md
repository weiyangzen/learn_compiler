# Research: sources/linux/drivers/i3c/master/mipi-i3c-hci/dat_v1.c

## Purpose
This file implements the v1 Device Address Table backend for MIPI I3C HCI. It maintains a cached copy of 8-byte DAT entries, manages free slots with a bitmap, and mirrors mutations to MMIO registers.

## Important APIs/Data Structures
`hci->DAT` stores cached `struct dat_words` entries and `hci->DAT_data` stores the allocation bitmap. Local helpers `hci_dat_w0_write()` and `hci_dat_w1_write()` update both cache and hardware. The exported `mipi_i3c_hci_dat_v1` operation table implements DAT initialization, allocation, free, address programming, flags, lookup, and restore.

## Control Flow
Initialization validates that the table is MMIO-backed and uses 8-byte entries, allocates cache and bitmap storage, and clears hardware entries. Allocation finds the first free bit, marks it used, and initializes default SIR/MR reject flags. Dynamic address programming writes the address and computed parity bit; static address programming writes the static-address field. Restore rewrites every cached entry after controller reset.

## Dependencies
The implementation depends on Linux bitmap, device-managed allocation, parity helpers, MMIO access, `hci.h`, and `dat.h`.

## Integration Points
`core.c` calls this backend during bus initialization, device attach/detach, IBI setup, and runtime resume. `cmd_v1.c` uses allocation and lookup during DAA and direct CCC command preparation.

## Risks
Only MMIO-backed 8-byte DAT entries are supported; other HCI table arrangements return `-EOPNOTSUPP`. `get_index()` only scans allocated bitmap entries, so stale bitmap state would hide hardware entries. Default SIR/MR rejection must be cleared explicitly when enabling IBI behavior.

## Test/Build Signals
Build signals include successful compilation with bitmap helpers. Runtime validation includes DAT clearing at init, correct parity bit programming, no slot leaks across attach/detach and v1 DAA, and successful DAT restore after `i3c_hci_rpm_resume()`.
