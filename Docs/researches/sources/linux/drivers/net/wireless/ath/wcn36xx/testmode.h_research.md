# Research: sources/linux/drivers/net/wireless/ath/wcn36xx/testmode.h

## Purpose
`testmode.h` defines the small WCN36XX testmode-facing ABI shared between the cfg80211 testmode implementation and the rest of the driver. It also provides a compile-time stub when nl80211 testmode support is disabled.

## Important APIs and Data Structures
- `struct ftm_rsp_msg` describes the firmware test-mode message header and flexible response payload: message ID, body length, response status, and bytes.
- `struct ftm_payload` wraps an FTM command type plus the embedded FTM response/message structure.
- `MSG_GET_BUILD_RELEASE_NUMBER` identifies the locally handled request for firmware/driver version reporting.
- `wcn36xx_tm_cmd()` is declared when `CONFIG_NL80211_TESTMODE` is enabled and stubbed to return `0` otherwise.

## Control Flow
- With testmode enabled, mac80211/cfg80211 code can call the real `wcn36xx_tm_cmd()` implementation in `testmode.c`.
- Without testmode enabled, the inline function accepts the same arguments but performs no operation and returns success, allowing the rest of the driver to compile without conditional call sites.

## Dependencies
- Includes `wcn36xx.h` for `ieee80211_hw`, `ieee80211_vif`, and driver context types.
- Depends on the compiler honoring `__packed` for the firmware-facing message layout.
- Controlled by the kernel config symbol `CONFIG_NL80211_TESTMODE`.

## Integration Points
- `testmode.c` consumes the FTM structures and command constant defined here.
- The driver's cfg80211/mac80211 registration can refer to `wcn36xx_tm_cmd()` without needing separate enabled/disabled implementations in callers.
- Firmware PTT message transport uses these structures as the userspace-facing envelope before forwarding through SMD.

## Risks
- The stub returning success when testmode is disabled can hide accidental invocations if callers expect `-EOPNOTSUPP`; this is a deliberate build simplification but affects diagnostics.
- `struct ftm_rsp_msg` has a flexible payload with length carried in the message, so all consumers must validate lengths before dereferencing.
- Packed layout is part of the userspace/firmware diagnostic ABI and should not be changed casually.

## Test and Build Signals
- Build both with and without `CONFIG_NL80211_TESTMODE` to confirm real and stub paths compile.
- Runtime validation for the enabled case is in `testmode.c`; this header itself is validated by ABI-compatible parsing of FTM payloads.
