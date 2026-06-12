# Research: sources/linux/drivers/net/wireless/realtek/rtw89/Kconfig

## Purpose
This Kconfig file defines configuration options for the Realtek rtw89 802.11ax/802.11be driver family, including core, PCI, USB, chip-family, concrete adapter modules, and debug/debugfs features.

## Important APIs/Data Structures
- `menuconfig RTW89` is the top-level tristate gated by `MAC80211`.
- Internal symbols include `RTW89_CORE`, `RTW89_PCI`, `RTW89_USB`, and chip-family symbols such as `RTW89_8851B`, `RTW89_8852A`, `RTW89_8852B_COMMON`, `RTW89_8852B`, `RTW89_8852BT`, `RTW89_8852C`, and `RTW89_8922A`.
- User-visible adapter symbols include PCI and USB variants for 8851B, 8852A, 8852B, 8852BT, 8852C, and 8922A.
- Debug symbols are `RTW89_DEBUG`, `RTW89_DEBUGMSG`, and `RTW89_DEBUGFS`.

## Control Flow
There is no runtime flow. Kconfig selection flow enables common core/transport/chip objects when a concrete adapter option is selected. PCI variants depend on `PCI`; USB variants depend on `USB`; all sit under top-level `RTW89`.

## Dependencies
The file depends on kernel Kconfig infrastructure and external symbols `MAC80211`, `PCI`, `USB`, and `CFG80211_DEBUGFS`. It selects `WANT_DEV_COREDUMP` through `RTW89_CORE`.

## Integration Points
The symbols feed the rtw89 `Makefile` object lists. Adapter selections determine which bus module and chip-family module are built and which common code is linked.

## Risks
Incorrect `select` relationships can produce link failures or missing transport/chip support. Debugfs correctly depends on both `RTW89_CORE` and `CFG80211_DEBUGFS`; changes must preserve that gate. Help text and module naming should stay aligned with Makefile outputs.

## Test/Build Signals
Signals include `allyesconfig`/`allmodconfig` coverage, building individual adapter modules, dependency prompts appearing only when PCI/USB are available, and `rtw89_core` including debug objects only under debug config.
