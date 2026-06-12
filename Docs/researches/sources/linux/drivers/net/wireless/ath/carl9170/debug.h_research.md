# Research: sources/linux/drivers/net/wireless/ath/carl9170/debug.h

## Purpose

`debug.h` defines the register groups and in-memory debug structures consumed by `debug.c`. It is the compile-time bridge between named CARL9170 hardware registers and the debugfs statistic/tally readers.

## Important APIs and data structures

- `struct hw_stat_reg_entry` stores a register address and its printable name.
- `STAT_MAC_REG`, `STAT_PTA_REG`, and `STAT_USB_REG` construct `hw_stat_reg_entry` entries from register-map macros.
- Register arrays `hw_rx_tally_regs`, `hw_phy_errors_regs`, `hw_tx_tally_regs`, `hw_wlan_queue_regs`, `hw_ampdu_info_regs`, and `hw_pta_queue_regs` define exactly what debugfs reads for each hardware view.
- `DEFINE_TALLY` and `DEFINE_STAT` size the counter arrays in `struct ath_stats` from the corresponding register arrays.
- `struct carl9170_debug_mem_rbe` and `struct carl9170_debug` provide the raw register-read ring and persistent sum/counter state.

## Control flow

This header has no runtime control flow beyond declarations. At compile time, the register arrays determine the sizes of `struct ath_stats` fields. At runtime, `debug.c` iterates those arrays, fills the `*_counter` fields by issuing multi-register reads, and for tally groups accumulates into `*_sum`.

## Dependencies

- Includes CARL9170 shared layout and protocol headers: `eeprom.h`, `wlan.h`, `hw.h`, `fwdesc.h`, and `fwcmd.h`.
- Includes `../regd.h` to keep debug structures in the same driver-private context as regulatory and hardware definitions.
- Depends on register names from `hw.h`, especially MAC and PTA register definitions.

## Integration points

- `debug.c` consumes every register array and `struct carl9170_debug`.
- `struct ar9170` in `carl9170.h` embeds `struct carl9170_debug`, allowing debugfs code to persist counter sums and raw register-read ring contents.
- `carl9170_debugfs_register()` and `carl9170_debugfs_unregister()` are declared here for use by the driver lifecycle code.

## Risks

- The register arrays are static constants in a header, so every translation unit including this file gets private copies. Current use is debugfs-centric, but adding broader includes would increase object size.
- `DEFINE_TALLY` and `DEFINE_STAT` depend on exact `name##_regs` symbols. Renaming arrays without matching macro users breaks compilation.
- Register names are copied into fixed 32-byte strings. Existing names fit, but longer future register macro names could be truncated by initializer constraints or require structure changes.

## Test and build signals

- Compile with `CONFIG_CARL9170_DEBUGFS` to ensure all generated stat arrays match debugfs users.
- Build failures around `ARRAY_SIZE(name##_regs)` or missing `AR9170_*_REG_*` macros are the main signal of integration drift.
- Runtime validation is indirect: debugfs hardware statistic files should display named lines corresponding to these arrays.
