# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/debug.h

## Purpose
Defines brcmfmac logging levels, logging macros, hex-dump tracing, and debugfs/coredump helper declarations or stubs.

## Important APIs/data structures
Message-level bit constants cover trace, info, data, control, headers, bytes, events, FIL, USB, scan, connection, BCDC, SDIO, msgbuf, PCIe, and firmware console domains. `brcmf_err`, `bphy_err`, `bphy_info_once`, `brcmf_info`, and `brcmf_dbg` centralize logging. `brcmf_dbg_hex_dump` emits tracepoint hexdumps and optional debug dumps. `brcmf_msg_level` is externally defined in `common.c`.

## Control flow
When DEBUG or tracing is enabled, debug output routes through `__brcmf_dbg` and honors `brcmf_msg_level`; otherwise most debug macros compile to `no_printk` and info uses `pr_info`. Debugfs and coredump helpers compile to real declarations in DEBUG builds and no-op/`-ENOENT` stubs otherwise.

## Dependencies
Uses Linux net ratelimiting, wiphy logging through callers, tracepoint hooks, and optional `CONFIG_BRCMDBG`/`CONFIG_BRCM_TRACING`.

## Integration points
Included throughout brcmfmac for consistent diagnostics and rate-limited error reporting. Debugfs helpers are used by core and feature code.

## Risks
Treating info as error in debug/tracing builds changes log severity. Rate limiting may hide repeated failures in non-debug builds. Callers must avoid expensive argument computation when macros compile out.

## Test/build signals
Multiple config builds should cover DEBUG, tracing, and non-debug branches. Runtime signals are module parameter `debug` controlling logs and tracepoint hexdumps.
