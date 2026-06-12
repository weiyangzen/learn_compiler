# Research: sources/linux/drivers/net/wireless/broadcom/b43legacy/rfkill.c

## Purpose
This file implements hardware RF-kill polling for b43legacy devices. It reads the physical radio-enable state, reports it to cfg80211/wiphy rfkill state, and turns the radio block on or off when the switch changes.

## Important APIs/Data Structures
The public functions are `b43legacy_is_hw_radio_enabled` and `b43legacy_rfkill_poll`. They operate on `struct b43legacy_wldev`, `struct b43legacy_wl`, `struct ieee80211_hw`, and SSB bus/device state. Hardware status is read through revision-specific `B43legacy_MMIO_RADIO_HWENABLED_*` registers.

## Control Flow
`b43legacy_is_hw_radio_enabled` checks different MMIO bits for core revisions before and after revision 3, with an early-started-state guard for old cores to avoid unsafe reads. `b43legacy_rfkill_poll` locks the driver mutex, powers up/enables the SSB device if polling before normal initialization, reads the hardware state, updates `dev->radio_hw_enable`, informs the wiphy through `wiphy_rfkill_set_hw_state`, calls `b43legacy_radio_turn_on` or `b43legacy_radio_turn_off` when the PHY radio state differs, then restores temporary SSB power state.

## Dependencies
The file depends on b43legacy status and MMIO helpers, SSB bus power management, mac80211/cfg80211 rfkill callbacks, and radio power helpers from `radio.c`.

## Integration Points
mac80211 invokes `b43legacy_rfkill_poll` as the hardware-rfkill poll callback. Main driver state tracks `radio_hw_enable` and `phy.radio_on`, while radio power transitions are delegated to the radio layer.

## Risks
Reading old-core hardware-enable registers before the device is started can fault on some systems, which is why the early status guard exists. Polling may temporarily power up a bus/device that is otherwise down, so cleanup must be balanced. Radio state changes occur under the driver mutex and must not race with normal start/stop paths.

## Test/Build Signals
Build with b43legacy and rfkill/mac80211 support. Runtime signals include correct `rfkill` state changes when the hardware switch is toggled, safe polling before full initialization, and no SSB power imbalance after early polls.
