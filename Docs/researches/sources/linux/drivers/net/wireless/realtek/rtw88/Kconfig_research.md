# Research: sources/linux/drivers/net/wireless/realtek/rtw88/Kconfig

## Purpose

`Kconfig` declares the configuration menu and dependency graph for the `rtw88` Realtek mac80211 driver family. It exposes user-selectable chipset and bus variants, defines hidden common symbols, and wires chip selections to the core, transport, and shared chip-family modules needed to build each adapter driver.

The top-level `menuconfig RTW88` controls visibility and depends on `MAC80211`. Individual adapter symbols then select common pieces such as `RTW88_CORE`, `RTW88_PCI`, `RTW88_USB`, `RTW88_SDIO`, and chip-family symbols like `RTW88_8822B`, `RTW88_8822C`, `RTW88_8723D`, `RTW88_8821C`, `RTW88_88XXA`, and `RTW88_8814A`.

## Important APIs and Data Structures

- `menuconfig RTW88` is the top-level tristate and names the core module family as Realtek 802.11ac wireless support.
- Hidden common symbols:
  - `RTW88_CORE` selects `WANT_DEV_COREDUMP`.
  - `RTW88_PCI`, `RTW88_SDIO`, and `RTW88_USB` represent transport layers.
  - Chip-family symbols (`RTW88_8822B`, `RTW88_8822C`, `RTW88_8723X`, `RTW88_8703B`, `RTW88_8723D`, `RTW88_8821C`, `RTW88_88XXA`, `RTW88_8821A`, `RTW88_8812A`, `RTW88_8814A`) control shared object compilation.
- User-visible adapter symbols include PCI, SDIO, and USB variants for 8822B/C, 8723D/8703B, 8821C/A, 8812A, and 8814A families.
- Debug symbols:
  - `RTW88_DEBUG` depends on `RTW88_CORE`.
  - `RTW88_DEBUGFS` depends on `RTW88_CORE`.
  - `RTW88_LEDS` is a bool with LED class dependency and defaults to enabled when supported.

## Control Flow

Kconfig evaluation is declarative:

1. The user enables `RTW88`, making the nested symbols visible.
2. Selecting a concrete adapter symbol checks its bus dependency (`PCI`, `MMC`, or `USB`).
3. The adapter symbol selects `RTW88_CORE`, the matching transport symbol, and the matching chip-family symbol.
4. The Makefile consumes those `CONFIG_RTW88_*` symbols to build the correct core, chip, and bus objects.
5. Optional debug and LED symbols enable extra objects or code paths elsewhere in the driver.

For example, `RTW88_8822BE` depends on `PCI` and selects `RTW88_CORE`, `RTW88_PCI`, and `RTW88_8822B`; the Makefile then builds `rtw88_core.o`, `rtw88_pci.o`, `rtw88_8822b.o`, and `rtw88_8822be.o`.

## Dependencies

- Top-level dependency: `MAC80211`.
- Bus dependencies:
  - PCI adapters depend on `PCI`.
  - SDIO adapters depend on `MMC`.
  - USB adapters depend on `USB`.
- `RTW88_CORE` selects `WANT_DEV_COREDUMP`.
- `RTW88_LEDS` depends on `LEDS_CLASS=y || LEDS_CLASS=MAC80211`.
- The Makefile in the same directory depends on these symbols matching object names and source-file availability.

## Integration Points

- Integrates with kernel configuration tools through the `drivers/net/wireless/realtek/rtw88` menu.
- Integrates with `Makefile` by supplying all `CONFIG_RTW88_*` symbols used in `obj-*` and per-module object lists.
- Provides the user-facing module descriptions that distribution kernels and users see when enabling Realtek adapters.
- Chip-family symbols allow multiple bus-specific adapters to share one chip implementation object.

## Risks

- A concrete adapter symbol that fails to select its chip-family or transport symbol will build an incomplete module set.
- A symbol added here must be mirrored in the Makefile; otherwise configuration can succeed while compilation omits the needed object.
- Overuse of `select` can force hidden dependencies without validating all lower-level prerequisites, so bus and framework dependencies must remain explicit.
- Debug options are separate from the top-level menu and need consistent preprocessor use in C files to avoid unused or missing code.

## Test and Build Signals

- `make olddefconfig` or menuconfig should present all adapter entries under `RTW88`.
- Matrix builds should cover representative built-in and module combinations for PCI, SDIO, and USB adapters.
- Build checks should confirm every user-visible adapter symbol produces a matching module object named in the help text where stated.
- `RTW88_DEBUG`, `RTW88_DEBUGFS`, and `RTW88_LEDS` should be toggled in builds to catch conditional object and preprocessor coverage.

