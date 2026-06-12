# Research: sources/linux/drivers/net/wireless/ath/ath11k/mhi.h

## Purpose
This header declares ath11k's PCI MHI lifecycle API and the small set of MHI/PCI register offsets used to reset MHI control state and clear vector doorbell/status registers.

## Important APIs/Data Structures
The public functions are `ath11k_mhi_start`, `ath11k_mhi_stop`, `ath11k_mhi_register`, `ath11k_mhi_unregister`, `ath11k_mhi_set_mhictrl_reset`, `ath11k_mhi_clear_vector`, `ath11k_mhi_suspend`, `ath11k_mhi_resume`, and `ath11k_mhi_coredump`.

Register constants include `PCIE_TXVECDB`, `PCIE_TXVECSTATUS`, `PCIE_RXVECDB`, `PCIE_RXVECSTATUS`, `MHISTATUS`, `MHICTRL`, and `MHICTRL_RESET_MASK`.

## Control Flow
The header defines the intended call order: register the MHI controller during PCI probe, start it during HIF power-up, stop it during power-down or suspend, use suspend/resume wrappers for system sleep, and unregister it during PCI removal. Reset helper declarations are used around PCI software/global reset flows.

## Dependencies
It includes `pci.h`, which provides `struct ath11k_pci` and the ath11k PCI private context. The coredump declaration depends on `struct mhi_controller` from Linux MHI headers transitively included by `pci.h`.

## Integration Points
`pci.c` uses these declarations for probe, remove, power management, and reset sequencing. `mhi.c` provides the implementation. Coredump integration uses `ath11k_mhi_coredump` before packaging MHI RDDM and paging memory into ath11k dump data.

## Risks
The register offsets are hardware ABI values; using them on unsupported hardware revisions can corrupt unrelated registers. `ath11k_mhi_stop` takes an `is_suspend` flag because suspend requires a different MHI power-down path, so callers must pass the correct context.

## Test/Build Signals
Build should catch prototype drift between `mhi.h`, `mhi.c`, and `pci.c`. Runtime checks are successful MHI boot, clean remove/unregister, suspend/resume without MHI timeout, and reset paths that clear vector registers and MHICTRL state before reinitializing firmware.
