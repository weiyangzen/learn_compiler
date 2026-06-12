# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_pm.c

## Purpose
This file implements IOSM protocol-level power management. It coordinates AP/CP device sleep states, host sleep transitions, pending head-pointer doorbells, and wait-for-active behavior.

## Important APIs/Data Structures
Exports include `ipc_pm_signal_hpda_doorbell`, `ipc_pm_wait_for_device_active`, `ipc_pm_trigger`, `ipc_pm_prepare_host_sleep`, `ipc_pm_prepare_host_active`, `ipc_pm_set_s2idle_sleep`, `ipc_pm_dev_slp_notification`, `ipc_pm_init`, and `ipc_pm_deinit`. It operates on `struct iosm_pm`, `union ipc_pm_cond`, host/device PM enums, and protocol doorbell macros.

## Control Flow
HPDA signaling first checks host sleep and link activation; if not allowed it records a pending update. PM triggers update condition bits for IRQ, host sleep, or link, then wake or sleep handlers update AP/CP state and send sleep-control doorbells. Suspend preparation waits for device active, sends host sleep through protocol, and marks host asleep; resume reverses that state. CP sleep notifications drive link sleep/active transitions.

## Dependencies
It depends on protocol definitions, doorbell macros, completions, atomic bit barriers, and device logging.

## Integration Points
`iosm_ipc_protocol.c` calls this for suspend/resume and device sleep handling. IMEM calls protocol PM wrappers. PM macros fire PCIe doorbells to CP.

## Risks
State-machine mismatches can leave HPDA updates pending or time out host sleep. Memory barriers around `host_sleep_pend` are important because completions can be triggered from IRQ-derived contexts.

## Test/Build Signals
Signals include successful suspend/resume without timeout uevents, pending HPDA updates flushed after wake, CP sleep notifications changing AP/CP states, and completions waking waiters within 500 ms.
