# Research: sources/linux/drivers/staging/rtl8723bs/include/rtw_wifi_regd.h

## Purpose
Declares cfg80211 regulatory-domain initialization and notifier functions for the driver.

## Important APIs/Data Structures
Functions are `rtw_regd_init`, which registers a `wiphy` with a notifier callback, and `rtw_reg_notifier`, the driver notifier for `struct regulatory_request` updates.

## Control Flow
During wiphy initialization, the driver registers regulatory handling. When the kernel regulatory core issues a request, the notifier updates driver/channel behavior according to the request.

## Dependencies
Depends on cfg80211 types `struct wiphy` and `struct regulatory_request`.

## Integration Points
Works with `ioctl_cfg80211.h` wiphy setup, channel plans from `rtw_mlme_ext.h`, and RF channel definitions from `rtw_rf.h`/`ieee80211.h`.

## Risks
Regulatory mistakes can enable prohibited channels or modes. Kernel regulatory API signatures may change across versions.

## Test/Build Signals
Runtime signals include successful wiphy registration, regulatory notifier invocation, and channel flags matching the active regulatory domain.
