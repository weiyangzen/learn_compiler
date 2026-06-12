# Research: sources/linux/drivers/net/wireless/ath/ath10k/Makefile

## Purpose
This Makefile defines ath10k core, bus modules, and optional feature object composition for the kernel build.

## Important APIs/Data Structures
- `obj-$(CONFIG_ATH10K) += ath10k_core.o` builds the core ath10k object.
- `ath10k_core-y` includes main core, mac80211, debug, HTC/HTT, TX/RX, WMI, BMI, hardware, P2P, and swap objects.
- Conditional core objects include spectral, testmode, trace, thermal, LED, station debugfs, WOW, coredump, and CE support.
- `ath10k_pci-y`, `ath10k_sdio-y`, `ath10k_usb-y`, and `ath10k_snoc-y` define bus-specific objects.
- `ath10k_pci-$(CONFIG_ATH10K_AHB) += ahb.o` links AHB support into the PCI transport object when enabled.
- `CFLAGS_trace.o := -I$(src)` supports local trace header inclusion.

## Control Flow
There is no runtime flow. Kbuild composes the ath10k core and selected transport modules based on Kconfig symbols, then conditionally adds feature support.

## Dependencies
- Consumes symbols from `ath10k/Kconfig`, mac80211 debugfs, PM, thermal, devcoredump, and nl80211 testmode configurations.
- AHB builds through the PCI object because it reuses PCI helper infrastructure and CE setup.

## Integration Points
- Core object exports services used by transport modules.
- `bmi.o` and `ce.o` are part of the selected files in this research group and provide boot messaging and copy-engine transport support.
- `ahb.o` integrates platform-driver probing into the ath10k PCI-style transport object.

## Risks
- Conditional object placement can create unresolved symbols if Kconfig dependencies drift from source usage.
- Linking AHB into `ath10k_pci.o` couples AHB build coverage to PCI configuration.
- Adding trace code without maintaining `CFLAGS_trace.o` can break trace builds.

## Test/Build Signals
- Build `CONFIG_ATH10K=m` with each transport option enabled separately and together where supported.
- Optional features should be covered by allmodconfig or targeted builds with debugfs, tracing, thermal, PM, devcoredump, and testmode enabled.
