# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/fwil.h

## Purpose
Declares firmware command IDs and typed convenience wrappers for the Firmware Interface Layer.

## Important APIs/data structures
Defines `BRCMF_C_*` command constants for version, up/down, monitor, scan, SSID, auth, keys, PM, country, revision info, AP, RSSI, BSS info, association lists, channel and scan timings, var get/set, and PMK. Declares data set/get APIs for commands, iovars, BSS-scoped iovars, and XTLV iovars. Inline wrappers convert integer values to/from little-endian for command, iovar, BSSCFG, and XTLV accesses, including 8/16/32-bit XTLV gets.

## Control flow
Callers choose the most specific helper: direct command for numeric firmware commands, iovar for named firmware variables, BSSCFG for per-BSS variables, and XTLV for typed-length-value extensions. Inline helpers marshal integer endianness before delegating to data helpers in `fwil.c`.

## Dependencies
Includes `debug.h` for FWIL debug logging macros and depends on `struct brcmf_if` from core declarations in including files.

## Integration points
Used by nearly all firmware-control paths: common preinit, features, cfg80211, P2P, CYW vendor operations, core reset, offload updates, and monitor mode.

## Risks
Command IDs are firmware ABI; wrong constants can alter unrelated firmware state. Inline query wrappers mutate caller buffers for little-endian marshalling. Callers must provide buffers of correct firmware structure size.

## Test/build signals
Compile coverage is broad. Runtime validation is successful firmware bring-up and no unexpected `-EBADE`, unsupported, or bus-down errors during normal operations.
