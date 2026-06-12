# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/Makefile

## Purpose
This Makefile defines how the iwlwifi MVM subdriver is built as `iwlmvm.o`, which source objects are included unconditionally, and which optional objects depend on kernel configuration symbols.

## Important APIs/Data Structures
- `obj-$(CONFIG_IWLMVM) += iwlmvm.o` builds the main MVM module/object when MVM support is enabled.
- `obj-$(CONFIG_IWLWIFI_KUNIT_TESTS) += tests/` enables the local KUnit tests directory.
- `iwlmvm-y` lists core object files such as firmware loading, mac80211 hooks, NVM, RX/TX, binding, station, scan, time events, rate scaling, power, coexistence, FTM, RFI, MLD support, PTP, and time sync.
- Conditional object lists include `debugfs.o debugfs-vif.o`, `led.o`, `d3.o`, and `vendor-cmd.o`.
- `subdir-ccflags-y += -I $(src)/../` exposes the parent iwlwifi include path.

## Control Flow
Kbuild evaluates configuration variables and appends object files to `iwlmvm.o`. Core MVM features always compile into `iwlmvm-y`; debugfs, LED, PM sleep/D3, MEI vendor commands, and KUnit tests are included only when the matching `CONFIG_*` symbols are enabled.

## Dependencies
- Depends on kernel Kbuild semantics for composite objects.
- Depends on the parent `drivers/net/wireless/intel/iwlwifi` include directory for shared headers.
- Feature coverage depends on configuration symbols: `CONFIG_IWLMVM`, `CONFIG_IWLWIFI_KUNIT_TESTS`, `CONFIG_IWLWIFI_DEBUGFS`, `CONFIG_IWLWIFI_LEDS`, `CONFIG_PM_SLEEP`, and `CONFIG_IWLMEI`.

## Integration Points
- Controls whether `mvm/d3.c` participates in suspend/resume builds.
- Controls whether `mvm/debugfs.c` and `mvm/debugfs-vif.c` expose debugfs surfaces.
- Pulls in MLD-related MVM files (`mld-key.o`, `mld-mac.o`, `link.o`, `mld-sta.o`, `mld-mac80211.o`) alongside legacy MVM paths.
- Adds `vendor-cmd.o` only for IWLMEI integration.

## Risks
- Missing an object from `iwlmvm-y` can produce unresolved symbols only under specific configs.
- Conditional objects can hide build breakage unless all relevant config combinations are tested.
- Include path changes in the parent directory would affect nearly every MVM source file.

## Test/Build Signals
- Build with `CONFIG_IWLMVM=y/m` for baseline object composition.
- Build with `CONFIG_IWLWIFI_DEBUGFS`, `CONFIG_PM_SLEEP`, `CONFIG_IWLWIFI_LEDS`, `CONFIG_IWLMEI`, and `CONFIG_IWLWIFI_KUNIT_TESTS` toggled to validate conditional object coverage.
- Linker errors are the primary signal for missing source-object dependencies.
