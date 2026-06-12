# Research: sources/linux/drivers/mmc/host/sdhci-cqhci.h

## Purpose
`sdhci-cqhci.h` is a small helper header for drivers that combine SDHCI with CQHCI support. It provides a reset wrapper that deactivates command queue state before a full SDHCI reset, without creating a stronger module-level dependency than including the CQHCI and SDHCI headers.

## Important APIs and Data Structures
- `sdhci_and_cqhci_reset(struct sdhci_host *host, u8 mask)` is the only helper. It checks `MMC_CAP2_CQE`, `SDHCI_RESET_ALL`, and `host->mmc->cqe_private`; when all are present, it calls `cqhci_deactivate(host->mmc)` before `sdhci_reset(host, mask)`.
- The helper operates on existing `struct sdhci_host`, `struct mmc_host`, and CQHCI private state rather than defining new persistent data.

## Control Flow
Callers use this helper in place of `sdhci_reset` when a controller may have CQE enabled. For partial resets that do not include `SDHCI_RESET_ALL`, it directly falls through to `sdhci_reset`. For full resets with active CQE state, it deactivates CQHCI first so SDHCI reset does not leave queue state inconsistent.

## Dependencies
The header includes `cqhci.h` and `sdhci.h`, so it depends on MMC CQHCI definitions, `MMC_CAP2_CQE`, and the SDHCI reset API. It is included by SDHCI host drivers that optionally support CQHCI, such as the Broadcom STB and i.MX eSDHC drivers in this work item.

## Integration Points
- Used by CQHCI-capable SDHCI platform drivers as their `.reset` implementation or within variant reset wrappers.
- The integration contract is that `mmc->cqe_private` is initialized by `cqhci_init` and MMC caps advertise CQE before the helper attempts deactivation.

## Risks
- The helper only handles full resets; drivers requiring CQHCI coordination for command/data-only resets must add their own handling.
- If a driver advertises `MMC_CAP2_CQE` before `cqe_private` is ready, the guard prevents deactivation, which is safe but may hide ordering issues.
- Because this is a header inline, behavior is duplicated into each including driver and changes affect all users at compile time.

## Test and Build Signals
- Build signal is successful compilation of CQHCI-capable SDHCI drivers including this header.
- Runtime signal is clean recovery from full SDHCI resets while CQE is active, with no stuck CQHCI halt/task state after reset.
- Negative tests should reset a non-CQE host and a CQE-capable host before `cqe_private` is initialized to confirm the guards are harmless.
