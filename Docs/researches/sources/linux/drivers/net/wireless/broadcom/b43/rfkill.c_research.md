# Research: sources/linux/drivers/net/wireless/broadcom/b43/rfkill.c

## Purpose
`rfkill.c` connects b43 hardware radio-enable state to the Linux rfkill framework. It polls the hardware switch, updates b43 cached state, reports hardware rfkill state to wiphy, and synchronizes software radio state when needed.

## Important APIs/Data Structures
- `b43_is_hw_radio_enabled(struct b43_wldev *dev)` reads `B43_MMIO_RADIO_HWENABLED_HI` and interprets `B43_MMIO_RADIO_HWENABLED_HI_MASK`; the radio is enabled when the masked bit is clear.
- `b43_rfkill_poll(struct ieee80211_hw *hw)` is the poll callback used by the wireless stack.
- Important device state includes `wl->current_dev`, `dev->radio_hw_enable`, and `dev->phy.radio_on`.

## Control Flow
`b43_rfkill_poll()` converts `ieee80211_hw` to `struct b43_wl`, locks `wl->mutex`, and ensures the device is temporarily powered and enabled if it is not initialized. It then reads hardware radio state. If the state changed, it updates `dev->radio_hw_enable`, logs the new status, reports the inverse state to `wiphy_rfkill_set_hw_state()`, and calls `b43_software_rfkill()` when hardware and software radio states differ. If it brought the device up only for polling, it disables the device and permits bus powerdown before unlocking.

## Dependencies
- Includes `b43.h` for b43 core state, status helpers, MMIO access, logging, bus power management, device enable/disable, and software rfkill handling.
- Uses mac80211/wiphy types through declarations available from included b43 headers.
- Depends on rfkill integration through `wiphy_rfkill_set_hw_state()`.

## Integration Points
- Called by the mac80211/wiphy rfkill polling mechanism.
- Integrates with b43 power management via `b43_bus_powerup()`, `b43_device_enable()`, `b43_device_disable()`, and `b43_bus_may_powerdown()`.
- Integrates with b43 radio control via `b43_software_rfkill()`.

## Risks
- The polling path can temporarily power up an otherwise uninitialized device; failure handling must preserve the lock and power state.
- `wl->current_dev` must be valid when polling runs.
- Hardware state is inverted when passed to wiphy because rfkill expects blocked state, while `enabled` is radio-on state.
- Incorrect state synchronization can leave software radio state inconsistent with the physical switch.

## Test/Build Signals
- Compilation validates access to MMIO constants and b43 power/rfkill helpers.
- Runtime signals include correct log messages on hardware switch changes and correct rfkill blocked/unblocked state in userspace.
- Power-management testing should verify that polling a down device returns it to the previous disabled/powerdown state.
