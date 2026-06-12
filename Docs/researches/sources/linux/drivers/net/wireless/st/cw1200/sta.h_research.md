# Research: sources/linux/drivers/net/wireless/st/cw1200/sta.h

## Purpose
This header declares CW1200 mac80211 station/AP callback functions, WSM callbacks, event workers, and internal helpers implemented mainly in `sta.c`.

## Important APIs/data structures
The API includes mac80211 operations for start/stop, interface management, configuration, filters, TX queue parameters, stats, keys, RTS threshold, flush, multicast preparation, STA add/remove/notify, BSS info changes, AMPDU action, and TIM updates. Internal APIs include PM setting, setup MAC, join/unjoin workers, filtering/listening helpers, UAPSD, CQM BSS-loss state machine, and AP multicast/TIM workers.

## Control flow
The header groups function declarations by role: mac80211 API, WSM callbacks, WSM event workers, internal API, AP-specific functions, and suspend/resume indication handling. The inline `cw1200_cqm_bssloss_sm` wraps the underlying state-machine function with `bss_loss_lock`.

## Dependencies
It references mac80211 structures, WSM power/EDCA/join/suspend structures, and `struct cw1200_common`. Implementations depend on `sta.c`, with some functions called from scan, PM, WSM, and main code.

## Integration points
`main.c` uses these declarations for the `ieee80211_ops` table and work initialization. `scan.c` calls listening/filtering helpers and CQM state transitions. `pm.c` calls `cw1200_set_pm`. WSM receive code calls join/suspend callbacks.

## Risks
Many functions have implicit locking requirements not expressible in prototypes. The CQM inline enforces one lock path; callers of other helpers must know whether TX, scan, or config locks are required.

## Test/build signals
Compilation validates the callback signatures expected by mac80211 and WSM code. Runtime signals are stable callback dispatch from mac80211 and WSM without lockdep warnings or unresolved symbols.
