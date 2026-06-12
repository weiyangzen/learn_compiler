# Research: sources/linux/drivers/s390/char/sclp_ap.c

## Purpose
Provides SCLP configure/deconfigure operations for s390 crypto AP adapters.

## Important APIs/Data Structures
Defines AP command words `SCLP_CMDW_CONFIGURE_AP` and `SCLP_CMDW_DECONFIGURE_AP`. `struct ap_cfg_sccb` contains only an SCCB header. Exports `sclp_ap_configure()` and `sclp_ap_deconfigure()`.

## Control Flow
Both public functions call `do_ap_configure()`, which checks `SCLP_HAS_AP_RECONFIG`, allocates a DMA page SCCB, embeds the low 8 bits of AP ID into the command word, submits a synchronous request, accepts response codes `0x0020`, `0x0120`, `0x0440`, and `0x0450`, then frees the page.

## Dependencies
Depends on `sclp_sync_request()`, `sclp.h`, exported AP reconfiguration facility bit, page allocation, and Linux export support.

## Integration Points
Called by AP bus or crypto adapter management code to request firmware-level configuration changes.

## Risks
Only low 8 bits of `apid` are encoded. Unsupported facility returns `-EOPNOTSUPP`. Unexpected response codes are collapsed to `-EIO` with a warning.

## Test/Build Signals
Build verifies exported symbols and SCLP facility macros. Runtime signals are response-code warnings, AP device state changes, and `-EOPNOTSUPP` on machines without AP reconfiguration.
