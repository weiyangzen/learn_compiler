# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/fwil.c

## Purpose
Implements the Firmware Interface Layer helpers for sending commands, iovars, BSS-scoped iovars, and XTLV payloads to firmware.

## Important APIs/data structures
Exports `brcmf_fil_cmd_data_set/get`, `brcmf_fil_iovar_data_set/get`, `brcmf_fil_bsscfg_data_set/get`, and `brcmf_fil_xtlv_data_set/get`. Internal helpers build iovar buffers, BSS-prefixed `bsscfg:` buffers, and XTLV-packed buffers using the driver's shared `proto_buf`.

## Control flow
All public data helpers take `drvr->proto_block` mutex, build or log request buffers, then call `brcmf_fil_cmd_data`. That function rejects commands unless the bus is up, clamps data length to `BRCMF_DCMD_MAXLEN`, dispatches to `brcmf_proto_set_dcmd` or `brcmf_proto_query_dcmd`, translates negative firmware errors to `-EBADE` unless `ifp->fwil_fwerr` asks for raw firmware error, and returns status. Get helpers copy response bytes back from `proto_buf`.

## Dependencies
Uses Linux netdevice/kernel helpers, `brcmu_utils.h`, `brcmu_wifi.h`, `core.h`, `bus.h`, `debug.h`, `tracepoint.h`, `xtlv.h`, `fwil.h`, and `proto.h`.

## Integration points
Common preinit, feature probing, cfg80211, P2P, CYW vendor auth, flow/offload configuration, and core reset commands all use FWIL helpers.

## Risks
The shared `proto_buf` requires strict mutex coverage. Iovar buffer construction returns `-EPERM` on overflow. Raw firmware error mode is per-interface state and must be reset by callers. This snapshot includes a duplicated return line in `brcmf_create_bsscfg`, which is a build/logic risk.

## Test/build signals
Build should catch duplicate/malformed code. Runtime signals include firmware command success during preinit, feature probing, scan/auth operations, and debug FIL logs when enabled.
