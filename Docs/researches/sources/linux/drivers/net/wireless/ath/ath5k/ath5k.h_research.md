# Research: sources/linux/drivers/net/wireless/ath/ath5k/ath5k.h

## Purpose

This header is the central ath5k hardware and driver contract. It defines chipset IDs, revision constants, register-access helpers, tuning constants, RX/TX status abstractions, interrupt masks, capability structures, the main `struct ath5k_hw`, bus hooks, and prototypes for the hardware, PHY, DMA, queue, EEPROM, GPIO, rfkill, and descriptor layers.

## Important APIs/Data Structures

- `struct ath5k_hw` is the primary per-device state: mac80211 handles, bus/device pointers, locks, descriptor pools, RX/TX queues, beacon state, statistics, ANI/calibration state, hardware revision data, EEPROM-backed capabilities, TX power state, and descriptor function pointers.
- `struct ath5k_capabilities`, `struct ath5k_statistics`, `struct ath5k_txq`, `struct ath5k_txq_info`, `struct ath5k_tx_status`, and `struct ath5k_rx_status` are the major shared data structures used by `base.c`, `caps.c`, `desc.c`, and hardware helpers.
- `enum ath5k_version`, `enum ath5k_radio`, `enum ath5k_driver_mode`, `enum ath5k_int`, `enum ath5k_power_mode`, and calibration/bandwidth/antenna enums encode hardware generation and runtime mode decisions.
- Register helpers such as `ath5k_hw_reg_read()`, `ath5k_hw_reg_write()`, `AR5K_REG_SM()`, `AR5K_REG_MS()`, and bit-manipulation macros provide the common MMIO access path.
- Bus integration is represented by `struct ath_bus_ops`, plus inline wrappers for EEPROM reads and cacheline-size discovery.

## Control Flow

- Probe-time setup allocates `struct ath5k_hw` elsewhere, then `ath5k_init_ah()` and `ath5k_hw_init()` populate the fields and use this header's prototypes to call into reset, EEPROM, capability, descriptor, PHY, and queue modules.
- Runtime RX/TX setup uses descriptor function pointers in `struct ath5k_hw`, initialized by `ath5k_hw_init_desc_functions()`, so higher layers can submit and process descriptors without branching on every hardware revision.
- Interrupt handling uses `enum ath5k_int` masks stored in `ah->imask` and programmed through `ath5k_hw_set_imr()`.
- Channel, beacon, and calibration flows share state through `ah->curchan`, `ah_current_channel`, beacon timer fields, calibration timestamps, and ANI state.

## Dependencies

- Kernel networking APIs from `mac80211` and `cfg80211` provide `struct ieee80211_hw`, bands, channels, rates, VIFs, and interface modes.
- Linux MMIO, interrupt, LED, average/EWMA, and type helpers provide low-level infrastructure.
- Local ath5k headers `desc.h`, `eeprom.h`, `debug.h`, and `ani.h` are included directly, and the shared ath core header `../ath.h` supplies `struct ath_common` and regulatory/common helpers.

## Integration Points

- `base.c` consumes most public declarations for mac80211 lifecycle, RX/TX queues, beacon handling, reset, and logging.
- `attach.c` uses the hardware revision, EEPROM, capability, crypto, LED, and radio declarations to initialize and deinitialize hardware.
- `caps.c` fills `struct ath5k_capabilities` using EEPROM headers and silicon version fields from `struct ath5k_hw`.
- `desc.c` consumes descriptor-related prototypes and fills `ah_setup_tx_desc`, `ah_proc_tx_desc`, and `ah_proc_rx_desc`.
- Bus-specific PCI/AHB code depends on `ath_bus_ops` and the register access wrappers.

## Risks

- `ATH_STAT_*` defines reserve only `DECLARE_BITMAP(status, 4)` bits while defining bit 4 for `ATH_STAT_RESET`; any audit or port should verify the intended bitmap size and bit numbering.
- Many macros depend on a visible local variable named `ah`, especially TX power and descriptor field macros, so careless reuse outside expected contexts can break compilation or behavior.
- Register access differs under `CONFIG_ATH5K_AHB`; assumptions valid for PCI MMIO may be wrong on SoC WMAC devices.
- Descriptor, queue, and interrupt structures encode hardware ABI details. Field-size or alignment changes would directly affect DMA-visible memory.
- The header exposes a broad cross-module surface, so changes to `struct ath5k_hw` or helper semantics can ripple through most ath5k source files.

## Test/Build Signals

- Build signal: compile ath5k with both PCI and, where available, `CONFIG_ATH5K_AHB` paths to validate register wrappers and bus hooks.
- Build signal: enable and disable `CONFIG_ATH5K_DEBUG` to check that debug declarations and inline no-op replacements match call sites.
- Runtime signal: successful `ath5k_init_ah()` logging of MAC/PHY/radio revisions indicates many of these declarations match the hardware initialization path.
- Runtime signal: stable RX/TX traffic, beaconing, interrupts, rfkill, and debugfs statistics validate that the shared state layout and masks are consistent across modules.
