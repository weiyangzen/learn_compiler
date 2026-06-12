# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/Makefile

## Purpose
This Makefile defines the build composition for the Intel iwlwifi MLD driver object. It selects the core object, optional tests, and optional feature objects based on Kconfig.

## Important APIs/data structures
The main build target is `iwlmld.o`, enabled by `CONFIG_IWLMLD`. Object lists are accumulated in `iwlmld-y`. Conditional objects include `debugfs.o` for `CONFIG_IWLWIFI_DEBUGFS`, `led.o` for `CONFIG_IWLWIFI_LEDS`, and `d3.o` for `CONFIG_PM_SLEEP`. `subdir-ccflags-y` adds the parent iwlwifi include directory.

## Control flow
There is no runtime control flow. At build time, kbuild combines the listed `.o` files into `iwlmld.o`, includes KUnit tests when configured, and compiles optional objects according to config symbols.

## Dependencies
The object list references many MLD subsystems: mac80211 glue, firmware, power, interfaces, links, RX/TX, scan, stations, aggregation, keys, AP mode, thermal, low latency, MLO, PTP/time sync, FTM, NAN, and optional D3/debugfs/LED support.

## Integration points
This file is the integration point that determines whether the source files in this work item are part of the built MLD driver. It also ensures files can include headers from `../` through the subdirectory compiler flag.

## Risks
Missing an object from `iwlmld-y` can leave declared APIs unresolved or silently disable functionality. Conditional compilation means D3 and debugfs APIs must have matching call-site guards elsewhere. The broad include path can hide missing explicit include dependencies.

## Test/build signals
Build signals include successful `CONFIG_IWLMLD` compilation, optional KUnit test discovery under `tests/`, debugfs builds with `CONFIG_IWLWIFI_DEBUGFS`, and PM sleep builds with `CONFIG_PM_SLEEP`.
