# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/types.h

## Purpose
This header collects brcmsmac shared board flags, supported PHY/core revision masks, configuration-test macros, logging helpers, write-flush helpers, multi-bool macros, and forward declarations used across the driver.

## Important APIs/Data Structures
Important constants include `BFL_*` and `BFL2_*` board flags, GPIO assignment flags, supported revision masks `D11CONF`, `NCONF`, `LCNCONF`, and `SSLPNCONF`, and derived PHY type support via `PHYTYPE`.

Macros such as `NREV_*`, `LCNREV_*`, `D11REV_*`, `PHYTYPE_IS`, `BRCMS_ISNPHY`, `BRCMS_ISLCNPHY`, `BRCMS_ISSSLPNPHY`, and `BRCMS_PHY_11N_CAP` encode compile-time supported revision checks plus runtime revision tests. `BCMMSG`, `bcma_wflush16`, `mbool*`, and `CEIL` are shared utilities. The file forward-declares common brcmsmac structs and declares `brcm_msg_level`.

## Control Flow
The macros implement conditional control flow in users: revision helpers first check whether a revision is compiled into the support mask and then compare runtime revision values. `BCMMSG` emits a wiphy error only when `BRCM_DL_INFO` is enabled. `bcma_wflush16` conditionally performs a read-after-write workaround on `CONFIG_BCM47XX`.

## Dependencies
It includes Linux type and I/O headers and expects PHY type constants from public headers in users that rely on `PHYTYPE`. Logging uses `wiphy_err`, and BCMA write-flush uses BCMA register accessors.

## Integration Points
Nearly every brcmsmac subsystem includes this file for board flags, revision gating, logging, and forward declarations. PHY, STF, PMU, rate, and main control code all depend on these macros to choose hardware-specific behavior.

## Risks
`CONF_RANGE` references `high` instead of its `hi` parameter, which would fail if used as written. Revision masks are compile-time support contracts; removing a bit can silently disable code paths even when runtime hardware reports that revision. Board flag bits are SROM contracts and must remain stable. `bcma_wflush16` behavior changes by platform config.

## Test/Build Signals
Build brcmsmac with representative configurations, especially `CONFIG_BCM47XX`, to cover conditional helpers. Static checks should flag unused or broken macros such as `CONF_RANGE`. Runtime signals include correct PHY revision gating, board-flag dependent behavior, logging level control, and read-after-write behavior on affected BCM47XX systems.
