# Research: sources/linux/drivers/mmc/host/sdhci-uhs2.c

## Purpose
`sdhci-uhs2.c` adds generic SDHCI UHS-II support on top of the standard SDHCI host implementation. It detects and initializes the UHS-II interface, exposes UHS-II host capabilities to the MMC core, programs UHS-II settings, builds UHS-II command packets, handles UHS-II responses and error interrupts, and wraps host registration/removal for UHS-II-capable controllers.

## Important APIs/data structures
Exported entry points are `sdhci_uhs2_dump_regs()`, `sdhci_uhs2_reset()`, `sdhci_uhs2_set_power()`, `sdhci_uhs2_set_timeout()`, `sdhci_uhs2_clear_set_irqs()`, `sdhci_uhs2_irq()`, `sdhci_uhs2_add_host()`, and `sdhci_uhs2_remove_host()`. Internal host operation replacements include `sdhci_uhs2_control()`, `sdhci_uhs2_request()`, `sdhci_uhs2_complete_work()`, and `sdhci_uhs2_thread_irq()`.

The code operates mainly on generic `struct sdhci_host`, `struct mmc_host`, `struct mmc_request`, `struct mmc_command`, `struct mmc_data`, and the UHS-II command payload stored in `cmd->uhs2_cmd`. It fills `mmc->uhs2_caps` from SDHCI UHS-II capability registers and uses `mmc->uhs2_sd_tran` and `mmc_card_uhs2()` to select UHS-II behavior.

## Control flow
`sdhci_uhs2_add_host()` runs generic `sdhci_setup_host()`, adds UHS-II capability bits for SDHCI v4 hosts, installs UHS-II MMC host ops when `MMC_CAP2_SD_UHS2` remains enabled, overrides completion and threaded IRQ callbacks, disables LED support, then calls `__sdhci_add_host()`. Removal performs a UHS-II full reset for live UHS-II cards before delegating to `sdhci_remove_host()`.

The MMC core reaches UHS-II controller operations through `sdhci_uhs2_control()`. `UHS2_PHY_INIT` runs optional platform pre-detect initialization, polls interface detection and lane synchronization, reads UHS-II capability blocks, resets the SD side, restores normal interrupt enables, and enables UHS-II error interrupts. `UHS2_SET_CONFIG` writes negotiated lane, PHY, FCU, retry, and data-gap settings. Clock, dormant-state, interrupt, and IOS operations are dispatched through the same switch.

Requests for non-UHS-II cards fall back to `sdhci_request()`. UHS-II requests suppress stop/SBC fields, check card presence, wait for command inhibit to clear, prepare DMA/data registers, program UHS-II transfer mode, arm the SDHCI timer, write the command packet, and complete through UHS-II command/data finish paths. Interrupt handling consumes UHS-II error status and command response interrupts before returning any remaining mask to the generic SDHCI IRQ handler.

## Dependencies
The file depends on generic SDHCI APIs from `sdhci.h`, register definitions from `sdhci-uhs2.h`, Linux polling/delay/module/regulator helpers, and MMC host/card definitions. It expects the MMC core to provide UHS-II operation enums, UHS-II command structures, capability negotiation, card-state helpers, and vqmmc2 regulator support.

## Integration points
The main integration point is host-driver registration: UHS-II-capable SDHCI drivers call `sdhci_uhs2_add_host()` and `sdhci_uhs2_remove_host()` instead of the plain SDHCI registration helpers. SDHCI platform ops can customize behavior through `host->ops->set_power`, `host->ops->set_clock`, `host->ops->uhs2_pre_detect_init`, and `host->ops->request_done`. The MMC core calls `mmc_host_ops.uhs2_control` during UHS-II attach and uses the installed request path for UHS-II transfers.

## Risks
UHS-II error handling must split SDHCI normal interrupts from UHS-II error and command interrupts exactly; mishandling masks can double-handle or drop errors. `sdhci_uhs2_set_power()` currently programs VDD2 as 1.8 V only, so broader voltage assumptions would need review. Command packet construction assumes prepared UHS-II payload byte order. Timeout calculation depends on `host->timeout_clk` and clamps large values. Request completion loops drain `mrqs_done` until empty, so reset and DMA-unmap ordering is critical after data errors.

## Test/build signals
Build with SDHCI v4 and UHS-II support enabled and with a host driver that calls these exported helpers. Runtime signals include successful interface-detect and lane-sync polling, correct `mmc->uhs2_caps` values after capability reads, UHS-II settings writes during attach, command packets visible in debug traces, clean response parsing for native and SD-TRAN commands, proper fallback for non-UHS-II cards, and error-injection paths that reset command/data state without leaking DMA mappings.
