# Research: sources/linux/include/linux/ssb/ssb_regs.h

## Purpose
This header is the central SSB register and bitfield catalog. It defines core control/status registers, ID fields, SPROM offsets across revisions, board flags, address-match fields, and related constants.

## Important APIs/Data Structures
The file primarily contains macros rather than functions. Important groups include SSB core register offsets, `SSB_TMSLOW`/`SSB_TMSHIGH` control bits, core ID/revision masks, interrupt flag masks, SPROM revision-specific offsets and bitfields, board flag definitions, and address-match decode fields. It also defines a small enum for address space categories.

## Control Flow
There is no runtime control flow. Drivers use these constants to compose reads, writes, masks, shifts, and feature tests against SSB MMIO and SPROM data.

## Dependencies
It depends only on the consumers having fixed-width integer and MMIO access support; the constants are consumed by `ssb.h` and the SSB core-driver headers.

## Integration Points
SSB bus discovery, SPROM parsing, device enable/disable logic, ChipCommon, PCI, Extif, MIPS, wireless, Ethernet, and embedded board code all use this register contract.

## Risks
The file encodes hardware ABI. Wrong offsets, masks, or shifts can corrupt device state, parse board calibration incorrectly, or mis-detect capabilities. Revision-specific SPROM fields require careful matching to the actual SPROM revision.

## Test/Build Signals
Signals include SPROM parsing tests for multiple revisions, hardware probe logs matching expected core IDs/revisions, address-match size/base decoding, and runtime validation on SSB boards with different board flags.
