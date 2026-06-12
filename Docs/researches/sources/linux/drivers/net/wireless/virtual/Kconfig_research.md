# Research: sources/linux/drivers/net/wireless/virtual/Kconfig

## Purpose
`Kconfig` defines the configuration menu entries for virtual wireless drivers under `drivers/net/wireless/virtual`. It lets kernel builders enable the mac80211 hardware simulator and the virt_wifi Ethernet-to-Wi-Fi wrapper.

## Important APIs/Data Structures
- `config MAC80211_HWSIM` is a tristate option named "Simulated radio testing tool for mac80211". It depends on `MAC80211` and builds the `mac80211_hwsim` module when selected as `M`.
- `config VIRT_WIFI` is a tristate option named "Wifi wrapper for ethernet drivers". It depends on `CFG80211` and enables a special rtnetlink device that presents Ethernet connectivity as Wi-Fi.
- The help text documents intended use: `MAC80211_HWSIM` is a developer testing tool and defaults conceptually to "N if unsure"; `VIRT_WIFI` is for wrapping Ethernet devices as Wi-Fi-like cfg80211 devices.

## Control Flow
Kconfig does not execute at runtime. During kernel configuration, dependency resolution determines whether these options are visible/selectable. The selected tristate values are emitted as `CONFIG_MAC80211_HWSIM` and `CONFIG_VIRT_WIFI`, which the sibling Makefile uses to include object files in the build.

## Dependencies
- `MAC80211_HWSIM` depends on the mac80211 stack.
- `VIRT_WIFI` depends on cfg80211.
- The file depends structurally on being sourced by the parent wireless Kconfig so the virtual driver submenu participates in kernel configuration.

## Integration Points
- `sources/linux/drivers/net/wireless/virtual/Makefile` maps the generated config symbols to `mac80211_hwsim.o` and `virt_wifi.o`.
- The help text points to `Documentation/networking/mac80211_hwsim` for simulator usage.
- Kernel test environments and Wi-Fi stack developers use `MAC80211_HWSIM` for simulated radios; networking setups use `VIRT_WIFI` for Wi-Fi representation over other network devices.

## Risks
- If dependencies are too weak, the corresponding C files may fail to build because required mac80211/cfg80211 symbols are unavailable. If too strong, valid test configurations become unavailable.
- Help text is part of user-facing configuration guidance; stale documentation paths or module names can mislead kernel builders.
- Because both options are tristate, built-in versus module configurations should be considered by init/registration code in the target drivers.

## Test/Build Signals
- Configuration tests should verify `MAC80211_HWSIM=m/y` is selectable only when `MAC80211` is enabled and produces `mac80211_hwsim`.
- Configuration tests should verify `VIRT_WIFI=m/y` is selectable only when `CFG80211` is enabled and produces `virt_wifi`.
- Build matrix coverage should include disabled, module, and built-in forms for each option where dependencies allow.
