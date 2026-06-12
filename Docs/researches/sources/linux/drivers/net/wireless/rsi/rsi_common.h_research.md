# Research: sources/linux/drivers/net/wireless/rsi/rsi_common.h

## Purpose
`rsi_common.h` provides common lightweight utilities and public core declarations shared across RSI 91x source files. It centralizes event waiting/signaling, kthread creation/termination helpers, firmware filename constants, queue status values, and selected cross-module prototypes.

## Important APIs/data structures
- `EVENT_WAIT_FOREVER` is the zero-timeout convention for blocking indefinitely.
- `FIRMWARE_RSI9113` names the default firmware file `rs9113_wlan_qspi.rps`.
- `QUEUE_NOT_FULL` and `QUEUE_FULL` are transport queue availability return values.
- `rsi_init_event()` initializes a wait queue and clears its atomic condition.
- `rsi_wait_event()` waits until an event condition is set or a timeout expires.
- `rsi_set_event()` sets the event condition and wakes waiters.
- `rsi_reset_event()` clears the condition.
- `rsi_create_kthread()` initializes a thread control block, starts a kernel thread, and stores completion/event state.
- `rsi_kill_thread()` marks a thread done, wakes it, and waits for completion.
- Cross-module prototypes include mac80211 detach/rfkill/ROC/WoWLAN helpers, common init/deinit/RX dispatch, station/VIF lookup helpers, and connected-channel lookup.

## Control flow
This header supplies inline control primitives rather than an owning runtime path. Threads in common, USB, and SDIO code follow the same pattern: initialize an `rsi_thread`, create it with `rsi_create_kthread()`, block inside the thread on `rsi_wait_event()`, wake it with `rsi_set_event()`, and terminate it with `rsi_kill_thread()`. The event helper uses an atomic condition plus a wait queue so events can be set by interrupt/URB contexts and consumed by worker threads.

The public prototypes let transport modules call into common and mac80211 code without circular includes. For example, USB/SDIO probe uses `rsi_91x_init()` and later `rsi_mac80211_detach()`/`rsi_91x_deinit()`, RX workers call `rsi_read_pkt()`, and timers call `rsi_roc_timeout()`.

## Dependencies
- Linux kthread, wait queue, completion, atomic, and SKB facilities.
- `struct rsi_common`, `struct rsi_hw`, `struct rsi_thread`, and related definitions from `rsi_main.h`, which includes this header indirectly in several source files.
- mac80211/cfg80211 types for VIF, WoWLAN, and channel helper prototypes.

## Integration points
- Included broadly by common, management, mac80211, SDIO, USB, power-save, and coexistence code.
- Defines the synchronization convention used by TX, SDIO RX, and USB RX threads.
- Provides common entry points exported or implemented across different RSI modules.

## Risks
- Inline event reset after wake can lose a signal if producers set the event while consumers are processing and before reset ordering is considered.
- `rsi_kill_thread()` assumes the target thread honors `thread_done`, wakes from its event, and completes; a thread blocked elsewhere can hang teardown.
- Header prototypes must stay synchronized with implementations as kernel APIs change.
- `FIRMWARE_RSI9113` is named for 9113 even though some code also handles 9116; firmware selection must be handled elsewhere.

## Test/build signals
- Build signals include all users compiling with consistent structure declarations and no duplicate/static inline conflicts.
- Runtime success signals: TX/RX threads wake on events, stop on teardown, and complete before memory is freed.
- Failure signals: disconnect hangs in `rsi_kill_thread()`, RX/TX events are missed, or queue status values are interpreted inconsistently by common and transport code.
