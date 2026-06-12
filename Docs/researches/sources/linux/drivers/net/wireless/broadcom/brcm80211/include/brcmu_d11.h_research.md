# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/include/brcmu_d11.h

## Purpose
This header defines shared Broadcom D11 channel-spec formats and the callback interface for encoding and decoding firmware chanspec values.

## Important APIs/Data Structures
It defines D11 I/O type constants `BRCMU_D11N_IOTYPE` and `BRCMU_D11AC_IOTYPE`, bit masks and shifts for D11N and D11AC channel, sideband, bandwidth, and band fields, and invalid chanspec marker `BRCMU_CHSPEC_INVALID`.

`enum brcmu_chan_bw` and `enum brcmu_chan_sb` describe generic bandwidth and sideband positions. `struct brcmu_chan` carries a firmware chanspec plus decoded channel attributes. `struct brcmu_d11inf` stores the selected I/O type and encode/decode function pointers. `brcmu_d11_attach` installs those callbacks.

## Control Flow
The header itself has no executable flow beyond declarations. Runtime code initializes `struct brcmu_d11inf`, calls `brcmu_d11_attach`, then invokes `encchspec` or `decchspec` through the installed callbacks.

## Dependencies
It has no direct include dependencies in this file, but its types use fixed-width integer aliases expected from Linux kernel headers in includers. Its implementation depends on `brcmu_wifi.h` and `brcmu_utils.h`.

## Integration Points
Shared Broadcom utility code implements this contract in `brcmutil/d11.c`. Drivers use the generic `struct brcmu_chan` form internally and translate to firmware-specific chanspecs at command and event boundaries.

## Risks
Chanspec bit layouts are firmware ABIs. D11N and D11AC reuse the same 16-bit word differently, so using the wrong `io_type` corrupts channel interpretation. The enum includes 80+80 MHz, but implementation support may reject that format.

## Test/Build Signals
Build `brcmutil/d11.c` and driver users. Tests should round-trip all supported bandwidth and sideband combinations, verify correct callback selection for D11N versus D11AC, and reject or warn on invalid chanspec fields.
