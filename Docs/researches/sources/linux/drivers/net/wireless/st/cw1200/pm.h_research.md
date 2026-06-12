# Research: sources/linux/drivers/net/wireless/st/cw1200/pm.h

## Purpose
This header declares CW1200 power-management state and APIs, with inline fallbacks when PM support is disabled.

## Important APIs/data structures
`struct cw1200_pm_state` stores an optional suspend state pointer, a stay-awake timer, an optional platform device pointer, and a spinlock. Under `CONFIG_PM`, it declares PM init/deinit, WoW suspend/resume, suspend readiness, and stay-awake helpers. Without PM, `cw1200_pm_stay_awake` is a no-op and `cw1200_can_suspend` returns success.

## Control flow
The header gates PM behavior at compile time. Callers can invoke `cw1200_pm_stay_awake` unconditionally, and the implementation either arms a timer or compiles away. mac80211 suspend/resume callbacks exist only when PM is configured.

## Dependencies
It references `struct cw1200_common`, `struct cw1200_suspend_state`, `struct ieee80211_hw`, and `struct cfg80211_wowlan` through including contexts. Implementation is in `pm.c`.

## Integration points
`struct cw1200_common` embeds `cw1200_pm_state`. `main.c` initializes/deinitializes it and conditionally registers WoW callbacks. Queue and scan code call `cw1200_pm_stay_awake` to prevent premature sleep.

## Risks
Non-PM builds do not enforce stay-awake timing or suspend checks. PM callers must respect conditional availability of `cw1200_wow_suspend` and `cw1200_wow_resume`.

## Test/build signals
Compile both `CONFIG_PM=y` and non-PM builds. Runtime PM signals are correct stay-awake behavior, suspend rejection while busy, and successful resume restoration.
