# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/btcoex.c

## Purpose
`btcoex.c` implements brcmfmac Bluetooth coexistence handling around critical protocol windows, especially DHCP. It detects active SCO/eSCO Bluetooth traffic, temporarily changes firmware `btc_params` to favor Wi-Fi during DHCP, and restores saved coexistence parameters afterward.

## Important APIs/Data Structures
- Public APIs include `brcmf_btcoex_attach()`, `brcmf_btcoex_detach()`, and `brcmf_btcoex_set_mode()`.
- `enum brcmf_btcoex_state` models DHCP coexistence states: idle, start, opportunity window, and forced-timeout restore.
- `struct brcmf_btcoex_info` stores active vif, timer, timeout, DHCP state flags, work item, cfg pointer, saved btc parameter registers, and saved-register flags.
- Firmware access helpers read/write the `"btc_params"` iovar.

## Control Flow
- Attach allocates state, initializes the timer and work item, and stores the pointer on cfg80211 driver state.
- `brcmf_btcoex_set_mode(DISABLED, duration)` treats the critical protocol start as DHCP start; if SCO/eSCO is detected and no session is active, it saves part-1 registers, writes temporary values, and schedules the state machine.
- The work handler first grants an opportunity window, then if DHCP is still active boosts Wi-Fi by saving/writing part-2 registers, and finally restores all saved registers and notifies cfg80211 that the critical protocol stopped.
- `brcmf_btcoex_set_mode(ENABLED, ...)` marks DHCP done and either cancels the timer and schedules cleanup or restores immediately.
- Detach synchronously shuts down the timer/work item and restores any saved state.

## Dependencies
- Includes brcmfmac core, debug, firmware iovar, P2P, cfg80211, and common Broadcom headers.
- Uses Linux timers, workqueues, allocation, and cfg80211 critical protocol notification.

## Integration Points
- Built into the common brcmfmac object list.
- Called by cfg80211 critical protocol handling paths through `brcmf_btcoex_set_mode()`.
- Uses interface 0 for firmware btc parameter reads/writes and the active vif for critical protocol completion notification.

## Risks
- Firmware register changes are stateful; missing restore paths can leave Bluetooth or Wi-Fi coexistence degraded.
- The mode names are counterintuitive: `BRCMF_BTCOEX_DISABLED` starts the DHCP coexistence workaround and `ENABLED` ends it.
- Timer/work cancellation and `btci->vif` lifetime require care during interface removal and driver detach.
- The source has a duplicated debug string argument in SCO detection, which should be checked by compiler format warnings.

## Test/Build Signals
- Build brcmfmac with normal warning checks to catch format-string mismatches.
- Runtime tests should cover DHCP start/end with and without active SCO, timeout-driven restoration, detach during an active session, repeated starts returning `-EBUSY`, and firmware iovar failures.
