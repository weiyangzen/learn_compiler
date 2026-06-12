# Research: sources/linux/drivers/net/wireless/marvell/libertas_tf/Kconfig

## Purpose
`Kconfig` declares build-time configuration options for the Libertas Thinfirm driver family.

## Important APIs/data structures
It defines `LIBERTAS_THINFIRM`, `LIBERTAS_THINFIRM_DEBUG`, and `LIBERTAS_THINFIRM_USB`. `LIBERTAS_THINFIRM` is a tristate library option depending on `MAC80211` and selecting `FW_LOADER`. The USB option depends on both Thinfirm and USB.

## Control flow
There is no runtime flow. Kconfig selection controls which objects are compiled and whether debug macros in `deb_defs.h` expand to logging.

## Dependencies
The Thinfirm core depends on mac80211 and firmware loader support. The USB transport depends on the Thinfirm core and USB subsystem.

## Integration points
`Makefile` uses these config symbols to build `libertas_tf.o` and `libertas_tf_usb.o`. `deb_defs.h` checks `CONFIG_LIBERTAS_THINFIRM_DEBUG`.

## Risks
Incorrect dependencies can permit invalid build combinations, such as USB transport without the core or core without mac80211. Debug enablement changes compiled logging behavior through macros.

## Test/build signals
Build signals are Kconfig menu visibility and successful builds for core-only, USB-enabled, and debug-enabled configurations.
