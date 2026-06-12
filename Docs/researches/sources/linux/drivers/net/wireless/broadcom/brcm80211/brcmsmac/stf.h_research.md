# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/stf.h

## Purpose
This header declares the brcmsmac STF management interface used by core MAC, PHY, channel, and TX header paths.

## Important APIs/Data Structures
The API includes attach/detach, temperature update, automatic single-stream algorithm channel calculation, per-band single-stream update, PHY TX antenna update, TX chain setting, STBC RX setting, PHY chain calculation, and two helpers for selecting PHY TX antenna fields from a ratespec.

It does not define the STF state structure itself; callers operate through `struct brcms_c_info` and `struct brcms_band`.

## Control Flow
There is no runtime flow in the header. Expected use is to calculate hardware chains during attach/setup, call `brcms_c_stf_attach`, update STF state when channel/band/rates/power conditions change, and use the TX antenna helpers while building transmit headers.

## Dependencies
It includes `types.h` for forward declarations and shared integer types. Implementations require D11, PHY HAL, channel, and core brcmsmac headers.

## Integration Points
Core initialization, periodic temperature handling, PHY/channel changes, and TX header generation include this contract. The API bridges high-level MAC policy and low-level PHY antenna/chain programming.

## Risks
Callers must pass initialized `brcms_c_info` and band state; the implementation assumes `wlc->stf`, `wlc->band`, and hardware pointers are valid. TX chain changes have hardware side effects, so they should be coordinated with MAC suspend or other serialization in the caller context.

## Test/Build Signals
Build users of the STF API. Runtime validation is covered by `stf.c`: chain calculation, STBC policy changes, antenna field selection, and temperature-driven chain updates.
