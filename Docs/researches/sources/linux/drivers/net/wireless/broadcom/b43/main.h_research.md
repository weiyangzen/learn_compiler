# Research: sources/linux/drivers/net/wireless/broadcom/b43/main.h

## Purpose

`main.h` is the public intra-driver interface for core routines implemented in `main.c`. It exposes logging configuration, simple rate classification helpers, shared memory accessors, TSF and host flag accessors, MAC/core control helpers, firmware request/release helpers, and power-save flag definitions used by PHY and support modules.

## Important APIs/Data Structures

- `b43_modparam_verbose` and `enum b43_verbosity` define log filtering levels from error through debug, with debug builds defaulting to verbose logging.
- `b43_is_cck_rate()` and `b43_is_ofdm_rate()` classify b43 hardware rate IDs. OFDM is defined as all non-CCK rates.
- `b43_ieee80211_antenna_sanitize()` validates a mac80211 antenna selection against available SPROM antenna masks.
- `b43_tsf_read()` and `b43_tsf_write()` expose 64-bit TSF access.
- `b43_shm_read32/16()` and `b43_shm_write32/16()` expose firmware shared-memory access by routing and offset.
- `b43_hf_read()` and `b43_hf_write()` access the 48-bit firmware host flag state.
- `b43_dummy_transmission()` provides a calibration/test transmission primitive used by PHY code.
- `b43_wireless_core_reset()`, `b43_wireless_core_phy_pll_reset()`, `b43_mac_suspend()`, `b43_mac_enable()`, `b43_mac_phy_clock_set()`, and `b43_mac_switch_freq()` expose core and MAC hardware controls.
- `B43_PS_ENABLED`, `B43_PS_DISABLED`, `B43_PS_AWAKE`, and `B43_PS_ASLEEP` are bit flags for `b43_power_saving_ctl_bits()`.
- `b43_do_request_fw()` and `b43_do_release_fw()` provide firmware blob lifecycle helpers.

## Control Flow

The header itself has no runtime control flow beyond inline rate helpers. It is included by code that needs to call into `main.c`, particularly PHY code needing MAC suspension, shared-memory access, power-control hooks, dummy transmissions, or firmware/core reset helpers.

The rate helpers are simple predicate calls used to decide how to program PLCP/PHY control fields. The power-save flags are passed into `b43_power_saving_ctl_bits()` to force hardware power-save state or device awake/asleep state.

## Dependencies

- Includes `b43.h`, which supplies `struct b43_wldev`, firmware structures, rate constants, and hardware definitions.
- Depends on bool and integer types indirectly through included kernel headers from `b43.h`.
- The prototypes bind to implementations in `main.c`; callers must also satisfy the locking and MAC-suspension expectations implemented there.

## Integration Points

- Serves as the bridge from PHY modules and other b43 components back into the driver core.
- The shared-memory and host-flag APIs are used by firmware-facing code for channel cookies, power control, QoS, crypto, beacon templates, and hardware capability negotiation.
- MAC suspend/enable helpers are integration points for register access sequences that must not race with firmware.
- Firmware request helpers allow PHY/core code to reuse the validated firmware cache mechanism rather than directly calling kernel firmware APIs.

## Risks

- `b43_is_ofdm_rate()` treats every non-CCK value as OFDM; callers must only pass valid b43 rate constants.
- The power-save API accepts contradictory flags and relies on implementation-side warnings; callers should avoid combining enabled/disabled or awake/asleep.
- Register/SHM/TSF helpers have hardware state assumptions that are not encoded in the prototypes, such as initialized device state and correct locking.
- `PAD_BYTES()` is a structure padding macro with generated member names; misuse in other headers can affect ABI layout.

## Test/Build Signals

- Compile success verifies that all exposed prototypes match `main.c`.
- Consumers should build under debug and non-debug configurations because `B43_VERBOSITY_DEFAULT` changes with `B43_DEBUG`.
- Runtime signals for this interface are indirect: successful firmware load, MAC suspend/enable sequences without warnings, correct SHM values, and absence of debug warnings about PHY/radio register access while MAC is enabled.
