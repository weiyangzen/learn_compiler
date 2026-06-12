# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/dvm/Makefile

## Purpose
This Makefile defines the DVM op-mode module composition for iwlwifi devices using DVM firmware.

## Important APIs/Data Structures
- `obj-$(CONFIG_IWLDVM) += iwldvm.o` builds the DVM module when the DVM Kconfig symbol is enabled.
- Core DVM objects include `main.o`, `rs.o`, `mac80211.o`, `ucode.o`, `tx.o`, `lib.o`, `calib.o`, `tt.o`, `sta.o`, `rx.o`, `eeprom.o`, `power.o`, `scan.o`, `rxon.o`, and `devices.o`.
- Optional objects are `led.o` under `CONFIG_IWLWIFI_LEDS` and `debugfs.o` under `CONFIG_IWLWIFI_DEBUGFS`.
- `ccflags-y += -I $(src)/../` lets DVM sources include headers from the parent iwlwifi directory.

## Control Flow
There is no runtime control flow. Kbuild uses this object list to link the DVM op-mode module and conditionally include LED/debugfs support.

## Dependencies
- Driven by `CONFIG_IWLDVM`, `CONFIG_IWLWIFI_LEDS`, and `CONFIG_IWLWIFI_DEBUGFS`.
- Depends on parent-directory iwlwifi headers and common module symbols selected by the top-level Makefile.

## Integration Points
- The DVM module integrates with the top-level `iwlwifi` module through op-mode registration and shared headers.
- Optional LED and debugfs objects align with top-level Kconfig feature selections.
- The selected object list covers major DVM runtime domains: mac80211 callbacks, firmware loading, RX/TX, EEPROM, calibration, thermal throttling, stations, power, scanning, and RXON state.

## Risks
- Missing an object from `iwldvm-objs` can create unresolved symbols or runtime feature gaps.
- Optional `debugfs.o` and `led.o` must be guarded consistently with their Kconfig symbols.
- Parent include path formatting is part of build integration; changing it may break DVM source includes.

## Test/Build Signals
- Build with `CONFIG_IWLDVM=m/y` should produce `iwldvm.o`.
- Additional builds with `CONFIG_IWLWIFI_LEDS` and `CONFIG_IWLWIFI_DEBUGFS` enabled should include `led.o` and `debugfs.o`.
- Linker errors in DVM builds are high-signal for missing object-list dependencies.
