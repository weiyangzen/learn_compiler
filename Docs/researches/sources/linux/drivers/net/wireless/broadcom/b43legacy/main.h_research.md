# Research: sources/linux/drivers/net/wireless/broadcom/b43legacy/main.h

## Purpose
`main.h` declares shared b43legacy core helpers used outside `main.c`: structure padding helpers, 2.4 GHz channel/frequency conversion, rate classification, TSF access, SHM access, hostflags access, dummy transmission, wireless core reset, MAC suspend/enable, and controller restart.

## Important APIs and Data Structures
- `PAD_BYTES()` and helper macros generate uniquely named padding bytes inside packed firmware/hardware structs.
- `b43legacy_freq_to_channel_bg()` and `b43legacy_channel_to_freq_bg()` convert 2.4 GHz frequencies and channels.
- `b43legacy_is_cck_rate()` and `b43legacy_is_ofdm_rate()` classify b43legacy rate constants.
- Declared APIs include TSF read/write, SHM read/write 16/32, hostflags read/write, dummy transmission, core reset, MAC control, and controller restart.

## Control Flow
Inline conversion helpers handle the channel 14 special case and otherwise use the standard 2.4 GHz 5 MHz spacing formula. Rate classification treats the four CCK rates explicitly and all other driver rate values as OFDM. Other functions are only prototyped here and implemented in `main.c`.

## Dependencies
The header includes `b43legacy.h`, so it depends on the central driver types and rate constants. It is used by files that need core accessors without directly owning main-driver state.

## Integration Points
`debugfs.c`, `dma.c`, `xmit.c`, and other b43legacy components use these declarations to access SHM, TSF, MAC state, and reset behavior. The padding macro is used by firmware/hardware struct definitions in related headers.

## Risks
The rate classification assumes only defined CCK values are non-OFDM; passing invalid rates can silently classify them as OFDM. Channel conversion only supports 2.4 GHz legacy operation, matching this driver but not newer b43 hardware. Padding macros affect packed layout and must remain stable for hardware-facing structs.

## Test/Build Signals
Build signals include successful compilation of all users of SHM/TSF/MAC prototypes and packed-struct padding. Runtime signals include correct channel/frequency reporting, valid rate encoding paths, successful debugfs TSF/SHM operations, and controller restart calls resolving to `main.c`.
