# Research: sources/linux/drivers/net/wireless/ath/ath11k/Kconfig

## Purpose

`Kconfig` defines the build-time configuration surface for the ath11k Qualcomm Technologies 802.11ax driver. It lets kernel builders select the core ath11k module, AHB and PCI bus frontends, and optional debug, debugfs, tracing, spectral scan, and channel frequency response support.

## Important APIs and data structures

The main symbol is `ATH11K`, a tristate depending on `MAC80211` and `HAS_DMA`. It selects `ATH_COMMON` and `QCOM_QMI_HELPERS`, establishing that ath11k is a mac80211-based wireless driver with DMA and Qualcomm QMI support.

`ATH11K_AHB` is a tristate bus support symbol depending on `ATH11K` and `REMOTEPROC`. `ATH11K_PCI` is a tristate depending on `ATH11K` and `PCI`; it selects `MHI_BUS`, `QRTR`, `QRTR_MHI`, and conditionally `PCI_PWRCTRL_PWRSEQ` when `HAVE_PWRCTRL` exists.

Optional booleans include `ATH11K_DEBUG`, `ATH11K_DEBUGFS`, `ATH11K_TRACING`, `ATH11K_SPECTRAL`, and `ATH11K_CFR`. Their dependencies express feature layering: debugfs requires `DEBUG_FS` and `MAC80211_DEBUGFS`; tracing requires `EVENT_TRACING`; spectral and CFR depend on ath11k debugfs and `RELAY`.

## Control flow

Kconfig control flow is dependency-driven. Selecting `ATH11K` makes the core driver available. Selecting a bus symbol such as `ATH11K_AHB` or `ATH11K_PCI` builds a transport module that depends on the core. Optional features become visible or buildable only when their parent symbols and kernel subsystems are enabled.

The dependency chain also drives Makefile object selection. For example, enabling `ATH11K_SPECTRAL` only becomes possible through `ATH11K_DEBUGFS`, and the Makefile later uses that symbol to add `spectral.o` to the ath11k core object.

## Dependencies

Core ath11k depends on mac80211 and DMA support. The AHB bus path depends on remoteproc support, while the PCI path depends on PCI, MHI, QRTR, and QRTR-over-MHI support. Debugfs/tracing/spectral/CFR options depend on their respective kernel infrastructure symbols.

The file also introduces module naming expectations in help text: the core module is `ath11k`, AHB support is a separate AHB bus module, and PCI support is a PCI bus module as reflected by the companion Makefile.

## Integration points

This Kconfig file integrates with the wireless driver menu hierarchy through its location under the ath wireless driver tree. Its symbols are consumed directly by `sources/linux/drivers/net/wireless/ath/ath11k/Makefile` to choose objects and modules. The selected subsystem symbols pull in common ath code, QMI helpers, MHI, QRTR, debugfs, relay, tracing, and power-control infrastructure required by the corresponding source files.

Users and distribution kernel configs interact with this file by enabling the supported bus path and optional diagnostics. Missing a bus symbol can leave the core selected but no hardware transport built.

## Risks

Incorrect dependencies can produce link failures or unusable configurations. For example, PCI support must select the MHI and QRTR layers it uses, while AHB support requires remoteproc. Optional features must stay behind their infrastructure dependencies; otherwise debugfs, relay, or tracing references in compiled objects would be unavailable.

Feature visibility also affects user expectations. `ATH11K_DEBUG` suggests enabling debug support if unsure, while debugfs/spectral/CFR expose operational or diagnostic interfaces; enabling them may alter build footprint and available debug surfaces.

## Test and build signals

Build signals are Kconfig matrix checks: `ATH11K=m` or `y`, AHB enabled and disabled, PCI enabled and disabled, and optional debugfs/tracing/spectral/CFR combinations. `make olddefconfig` or equivalent should resolve all selected dependencies without prompts that contradict the intended configuration.

Successful builds should produce the core `ath11k` module when `ATH11K=m`, `ath11k_ahb` when `ATH11K_AHB=m`, and `ath11k_pci` when `ATH11K_PCI=m`. Enabling spectral or CFR should also require and build debugfs/relay-backed code paths through the Makefile.
