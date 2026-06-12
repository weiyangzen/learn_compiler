# Research: sources/linux/drivers/net/wireless/ath/ath6kl/core.c

## Purpose
This file implements ath6kl core object creation, module parameters, shared initialization, RX/TX completion dispatch, and cleanup for AR600x SDIO/USB devices. It is the central bootstrap sequence between bus probe, BMI firmware boot, HTC/WMI setup, cfg80211 registration, and recovery/debug infrastructure.

## Important APIs/Data Structures
- Module parameters include `debug_mask`, `suspend_mode`, `wow_mode`, `uart_debug`, `uart_rate`, `ath6kl_p2p`, `testmode`, `recovery_enable`, and `heart_beat_poll`.
- `ath6kl_core_tx_complete()` and `ath6kl_core_rx_complete()` export bus-facing completion hooks into HTC.
- `ath6kl_core_create()` allocates the cfg80211/wiphy-backed `struct ath6kl`, initializes locks, queues, wait queues, semaphores, station aggregation state, defaults, and address/country state.
- `ath6kl_core_init()` attaches HTC transport type, creates the workqueue, initializes BMI, powers on hardware, reads target info, selects HW params, creates HTC, fetches firmware, initializes WMI, starts hardware, registers cfg80211/debugfs, creates the first station interface, and enables recovery if requested.
- `ath6kl_core_cleanup()` powers down and tears down recovery, workqueue, HTC, cookies, RX buffers, BMI, debug, firmware blobs, and cfg80211.
- `ath6kl_core_destroy()` frees the cfg80211/wiphy-backed object.

## Control Flow
Bus-specific probe code first calls `ath6kl_core_create()` to allocate and initialize host-side state. It then calls `ath6kl_core_init()` with mailbox or pipe HTC type. Core init attaches the correct HTC backend, creates a single-thread workqueue, initializes BMI, powers the target, reads target version/type, initializes hardware parameters, creates HTC, fetches firmware, sets compatibility capability bits for older AR6004 firmware, initializes WMI and core queues/buffers/cookies, applies module-parameter configuration, starts debug, boots hardware, refills RX buffers, registers cfg80211, creates debugfs, marks all VIF indices available, and creates the initial `wlan%d` station interface under rtnl and wiphy locks. Optional recovery setup follows if enabled.

Error paths unwind in reverse order from the point of failure: debug/RX buffers/WMI, HTC, power, BMI, and workqueue. Cleanup after successful init powers off HIF, destroys recovery and workqueue, cleans HTC/cookies/AMSDU/BMI/debug/firmware memory, and unregisters cfg80211. Destroy finally frees per-station aggregation allocations and the wiphy object through cfg80211 destroy.

## Dependencies
The file depends on ath6kl core definitions, HTC mailbox/pipe attach functions, HIF power operations, BMI, firmware initialization, WMI, RX/TX buffering, cfg80211, debug/debugfs, recovery, station aggregation allocation, Linux module parameters, workqueues, locks, queues, and vmalloc/kfree resource management.

## Integration Points
- Exported core create/init/cleanup/destroy APIs are used by SDIO and USB bus modules.
- BMI target info feeds hardware parameter selection and wiphy `hw_version`.
- HTC and WMI are initialized here and then used by cfg80211/data path.
- cfg80211 registration and the initial station interface are created from this core path.
- Module parameters control suspend/WoW policy, UART debug, P2P support, testmode, and firmware recovery behavior.
- RX/TX completion exports bridge bus/HIF code to HTC packet processing.

## Risks
- Initialization ordering is strict: target info and hardware params must precede firmware/WMI startup, and cfg80211 must be registered only after hardware capabilities are known.
- Error paths include a FIXME noting firmware blobs are not freed in all lower error cases, so resource unwinding needs attention.
- `ath6kl_core_create()` allocates per-station aggregation state and calls destroy on partial failure; lifetime must remain paired with cfg80211 allocation.
- Recovery and heartbeat polling depend on both module parameters and firmware capability bits.
- Workqueue, WMI, HTC, BMI, and firmware memory cleanup order must avoid use-after-free from pending work or transport callbacks.

## Test/Build Signals
- Build coverage requires both HTC transport variants, BMI, HIF, WMI, cfg80211, debug, recovery, and bus modules to link against exported core symbols.
- Runtime signals include successful probe, target info logging, firmware boot, initial `wlan%d` creation, RX/TX traffic through HTC completions, debugfs registration, and clean remove.
- Failure-injection tests should cover BMI init/read failure, HIF power failure, firmware fetch failure, WMI init failure, hardware start failure, cfg80211 registration failure, and initial interface creation failure to verify unwind paths.
