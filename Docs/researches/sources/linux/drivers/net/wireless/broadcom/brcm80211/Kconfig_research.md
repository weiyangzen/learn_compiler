# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/Kconfig

## Purpose
This Kconfig fragment defines Broadcom brcm80211 common utility, SoftMAC, tracing, and debug configuration options, and includes the FullMAC brcmfmac Kconfig.

## Important APIs/Data Structures
Key symbols are `BRCMUTIL`, `BRCMSMAC`, `BRCMSMAC_LEDS`, `BRCM_TRACING`, and `BRCMDBG`. `BRCMSMAC` selects BCMA, BRCMUTIL, firmware loading, and CORDIC support. `BRCM_TRACING` depends on ftrace support and either Broadcom driver. `BRCMDBG` enables extra debug code and selects device coredump support for brcmfmac.

## Control Flow
Kconfig evaluation exposes the SoftMAC driver option, conditionally enables LED support, sources `brcmfmac/Kconfig`, and presents tracing/debug choices when either brcmsmac or brcmfmac is selected.

## Dependencies
The fragment depends on kernel `MAC80211`, `CFG80211` through the sourced brcmfmac file, BCMA availability, tracing, and debug/coredump infrastructure.

## Integration Points
The sibling Makefile consumes these symbols to decide which subdirectories build. The sourced brcmfmac configuration controls FullMAC bus/protocol objects, while `BRCMDBG` and `BRCM_TRACING` alter compile flags and object lists.

## Risks
Dependency mistakes can expose drivers without required bus, firmware, or wireless stack support. `BRCMSMAC_LEDS` is derived rather than user-selected, so LED support depends on reachable GPIO and mac80211 LED symbols. Debug/tracing options add code paths and overhead.

## Test/Build Signals
Run kernel config/build combinations for brcmsmac only, brcmfmac only, both drivers, tracing enabled/disabled, and debug enabled/disabled. Expected module names are `brcmsmac.ko` and `brcmfmac.ko`.
