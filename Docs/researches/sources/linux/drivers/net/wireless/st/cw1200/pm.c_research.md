# Research: sources/linux/drivers/net/wireless/st/cw1200/pm.c

## Purpose
This file implements CW1200 mac80211 power-management and WoWLAN suspend/resume support.

## Important APIs/data structures
Public APIs are `cw1200_pm_init`, `cw1200_pm_deinit`, `cw1200_pm_stay_awake`, `cw1200_can_suspend`, `cw1200_wow_suspend`, and `cw1200_wow_resume`. Private `struct cw1200_suspend_state` records delayed-work timeouts, beacon-skipping state, and previous power-save mode. Static filter structures configure UDP and EtherType firmware filters during suspend.

## Control flow
Initialization sets up a stay-awake timer. Suspend rejects if stay-awake is active, TX queues are nonempty, configuration mutex cannot be taken, channel switch/join/scan are active, or hardware buffers do not drain quickly. It locks TX, installs firmware filters, optionally switches STA mode to legacy PS, snapshots delayed work, enables beacon skipping, suspends the BH loop, enables bus IRQ wake, and aborts if an RX event already arrived. Resume disables bus PM, releases scan lock, resumes BH, restores PS mode and beacon wakeup, resumes delayed work, removes filters, unlocks TX and configuration, and frees suspend state.

## Dependencies
It depends on WSM filter/PM commands, `sta.c` PM helper `cw1200_set_pm`, BH suspend/resume, bus `power_mgmt`, timers, and mac80211 WoWLAN callbacks.

## Integration points
`main.c` wires suspend/resume into `ieee80211_ops` when `CONFIG_PM` is enabled. SDIO/SPI device PM paths call `cw1200_can_suspend`.

## Risks
Many revert labels must restore locks, filters, work, and TX state correctly. `cw1200_wow_resume` assumes a non-NULL saved state; callers should resume only after successful suspend. Race handling around incoming IRQs is explicit but delicate.

## Test/build signals
Build with `CONFIG_PM`. Runtime signals are suspend rejection under active RX/TX/scan, successful WoW suspend with IRQ wake enabled, wake on device event, restored filters/PM state, and no stuck TX lock or scan semaphore.
