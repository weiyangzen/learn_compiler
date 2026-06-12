# Research: sources/linux/drivers/net/wireless/broadcom/b43/phy_common.c

## Purpose

`phy_common.c` implements the PHY abstraction layer shared across b43 PHY types. It selects the correct PHY operation table, manages PHY allocation/init/exit, wraps PHY and radio register access, handles firmware-facing PHY/radio locks, performs channel switching, software rfkill, TX power check scheduling, TSSI shared-memory reads, generic analog switching, 40 MHz checks, and bus-specific PHY clock forcing/reset helpers.

## Important APIs/Data Structures

- `b43_phy_allocate()` maps `dev->phy.type` to `b43_phyops_g`, `b43_phyops_n`, `b43_phyops_lp`, `b43_phyops_ht`, `b43_phyops_lcn`, or `b43_phyops_ac` depending on Kconfig, then calls the selected `allocate()` callback.
- `b43_phy_free()`, `b43_phy_init()`, and `b43_phy_exit()` implement common PHY lifecycle around operation callbacks.
- `b43_radio_read/write/mask/set/maskset()` and `b43_phy_read/write/copy/mask/set/maskset()` are the common register API. They call per-PHY callbacks when present and otherwise use generic MMIO control/data registers.
- `b43_radio_lock/unlock()` and `b43_phy_lock/unlock()` coordinate with firmware access and debug state.
- `b43_phy_put_into_reset()` and `b43_phy_take_out_of_reset()` implement bus-specific reset sequencing for BCMA and SSB.
- `b43_switch_channel()` updates the firmware channel cookie in shared memory, dispatches `phy->ops->switch_channel()`, sleeps for radio stabilization, and restores the old cookie on failure.
- `b43_software_rfkill()` wraps PHY rfkill with MAC suspend/enable and updates `phy->radio_on`.
- `b43_phy_txpower_check()` and `b43_phy_txpower_adjust_work()` coordinate scheduled TX power recalculation and deferred hardware adjustment.
- `b43_phy_shm_tssi_read()` extracts four TSSI samples, validates sentinel values, clears them, performs OFDM wrapping/CCK boost adjustment, and returns an average.
- `b43_phy_force_clock()` toggles forced-gated-clock bits for N/HT/AC PHYs.

## Control Flow

Initialization starts with `b43_phy_allocate()`, which selects the operation table from the already-discovered PHY type. `b43_phy_init()` ensures a channel definition is available, switches analog on, unblocks software rfkill, calls the PHY-specific `init()`, then switches to `phy->channel`. On failure it exits the PHY if needed, re-enables rfkill, and preserves `do_full_init`.

Register access wrappers assert that the MAC is suspended in debug builds. Reads reset `writes_counter`; writes increment it and force a flush after `B43_MAX_WRITES_IN_ROW` on PCI hosts. PHY operations may override full read/write or only `phy_maskset`; otherwise the generic control/data registers are used.

Channel switching first writes the channel cookie to firmware shared memory so firmware stops using the old channel, then calls the PHY-specific hardware switch. If that fails, the previous shared-memory channel cookie is restored.

TX power checking is periodic and rate-limited by `phy->next_txpwr_check_time` unless forced. The PHY-specific `recalc_txpower()` returns either done or need-adjust. Need-adjust schedules `wl->txpower_adjust_work`, where `adjust_txpower()` is called under `wl->mutex` if the device is started.

## Dependencies

- Includes every known PHY header: G, A, N, LP, HT, LCN, and AC.
- Includes `b43.h` and `main.h` for hardware access, shared-memory helpers, MAC power-save controls, logging, and bus helpers.
- Depends on BCMA and SSB APIs behind Kconfig for reset and clock forcing.
- Depends on mac80211 workqueue scheduling through `ieee80211_queue_work()`.

## Integration Points

- This file is the dispatch layer between `main.c` and PHY-specific implementations through `struct b43_phy_operations`.
- Channel switching integrates PHY hardware state with firmware shared memory at `B43_SHM_SH_CHAN`.
- TX power checking integrates periodic work in `main.c` with PHY-specific recalculation and adjustment callbacks.
- Radio/PHY lock helpers integrate firmware arbitration with register access sequences performed by PHY modules.
- Reset and clock helpers are used by common and PHY-specific initialization paths for BCMA/SSB hardware.

## Risks

- `b43_phy_init()` assumes callbacks such as `switch_analog`, `software_rfkill`, `init`, and `switch_channel` are present and correct for the selected PHY.
- Register access while the MAC is enabled is only warned about in debug builds; non-debug builds rely on caller discipline.
- `b43_switch_channel()` has a FIXME for 40 MHz channel cookie handling, so 40 MHz state may not be fully represented to firmware.
- TSSI reads treat zero and `B43_TSSI_MAX` as invalid samples and clear values after a successful read; callers must tolerate `-ENOENT`.
- `b43_is_40mhz()` dereferences `dev->phy.chandef`, so it requires a valid channel definition.
- The write flush heuristic is PCI-specific and depends on `writes_counter` being reset by reads.

## Test/Build Signals

- Build matrix should include each enabled `CONFIG_B43_PHY_*` option because operation-table selection is guarded by Kconfig.
- Runtime attach should show a supported PHY type followed by successful `b43_phy_allocate()` and `b43_phy_init()`.
- Channel-switch tests should verify shared-memory channel cookie restoration on PHY switch failure and stable operation after success.
- Debug builds can signal misuse through register access warnings, radio/PHY lock warnings, and reset/type warnings.
