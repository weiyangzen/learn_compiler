# Research: sources/linux/drivers/net/wireless/broadcom/b43/phy_common.h

## Purpose

`phy_common.h` defines the shared b43 PHY interface. It contains PHY register routing macros, version masks, antenna and interference enums, TX power result types, the central `struct b43_phy_operations` callback table, the central `struct b43_phy` runtime state, and prototypes for common PHY/radio helpers implemented in `phy_common.c`.

## Important APIs/Data Structures

- Register routing macros: `B43_PHY_CCK()`, `B43_PHY_N()`, `B43_PHY_N_BMODE()`, `B43_PHY_OFDM()`, and `B43_PHY_EXTG()` encode routing bits into PHY register constants.
- Version masks: `B43_PHYVER_ANALOG`, `B43_PHYVER_TYPE`, and `B43_PHYVER_VERSION` decode the PHY version register.
- `B43_MAX_WRITES_IN_ROW` limits consecutive PHY/radio writes before a flush read.
- `enum b43_interference_mitigation` models disabled, non-WLAN, manual WLAN, and automatic WLAN mitigation modes.
- Antenna enum defines fixed antenna IDs, automatic diversity variants, and defaults.
- `enum b43_txpwr_result` communicates whether TX power recalculation completed or requires deferred hardware adjustment.
- `struct b43_phy_operations` is the PHY callback contract for allocation, structure preparation, early hardware preparation, init/exit, PHY/radio access, rfkill, analog switching, channel switching, antenna selection, interference mitigation, TX power, and periodic work.
- `struct b43_phy` stores the active operation table, a union of PHY-private pointers, band support, GMODE state, revision/radio identifiers, radio state, TX power settings, channel definition, TX error counter, write flush counter, and debug lock flags.
- Public helper prototypes cover allocation/free/init/exit, hardware power control, PHY/radio access, reset, channel switch, rfkill, TX power scheduling, TSSI reads, generic analog switching, channel width checks, and PHY clock forcing.

## Control Flow

The header describes the control flow implemented by the common layer: discover PHY type in `main.c`, allocate a type-specific private structure through `b43_phy_allocate()`, initialize via `b43_phy_init()`, use common register wrappers during operation, schedule TX power checks, and call `b43_phy_exit()`/`b43_phy_free()` during shutdown.

The callback table separates mandatory operations from optional ones. Comments state that allocation/free/structure preparation/init/register access/rfkill/analog/channel/default-channel/TX recalculation are expected for complete PHYs, while exit, maskset, hardware power control, antenna selection, interference mitigation, TX adjustment, and periodic work can be optional under documented conditions.

## Dependencies

- Includes `<linux/types.h>` and `<linux/nl80211.h>`.
- Forward-declares `struct b43_wldev` and several PHY-private structures.
- Depends on cfg80211 channel definitions through `struct cfg80211_chan_def`.
- The concrete operation tables are supplied by individual PHY modules and selected by `phy_common.c`.

## Integration Points

- Primary interface between `main.c` and PHY-specific modules.
- The `struct b43_phy` instance is embedded in `struct b43_wldev` and read/written throughout driver init, config, interrupt recovery, and periodic work.
- PHY register routing macros are consumed by PHY-specific headers, including A/G/N-style register maps.
- TX power flags and work prototype integrate common PHY code with `wl->txpower_adjust_work`.
- Reset, rfkill, and clock prototypes are used by hardware init, band switching, and PHY-specific calibration paths.

## Risks

- The operation table comment says several callbacks must not be NULL, but this is mostly enforced by caller behavior rather than compile-time checks.
- `struct b43_phy` uses a union for PHY-private pointers in non-debug builds; using the wrong pointer can silently alias another PHY type. Debug builds intentionally avoid the union to catch invalid dereferences.
- Channel state is split between `chandef` and numeric `channel`; callers must keep them synchronized.
- The header exposes low-level register helpers without encoding MAC suspension or locking preconditions in types.
- Register routing macros can be misapplied to PHY types that expect raw offsets.

## Test/Build Signals

- Compile-time coverage across PHY Kconfig options checks callback table definitions and private pointer availability.
- Runtime signals include successful PHY allocation/init, correct band/channel setup, no debug lock warnings, and correct TX power work behavior.
- Static inspection should verify each enabled PHY operation table satisfies the callbacks actually used by `phy_common.c` and `main.c`.
