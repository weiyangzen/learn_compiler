# Research: sources/linux/drivers/mmc/host/sdhci-brcmstb.c

## Purpose
`sdhci-brcmstb.c` supports SDHCI controllers in Broadcom BRCMSTB and related SoCs. It provides SoC-specific SDHCI ops, configuration-register setup, clock gating, enhanced strobe, optional Command Queue Host Controller Interface (CQHCI), base-clock overrides, and suspend/resume save-restore handling.

## Important APIs and Data Structures
- `struct brcmstb_match_priv` is the per-compatible behavior table: optional config init, HS400 enhanced-strobe callback, register save/restore callback, SDHCI ops, and flags.
- `struct sdhci_brcmstb_priv` stores mapped CFG/BOOT register windows, saved register values, private flags, optional base clock, base frequency, and match data.
- `struct sdhci_brcmstb_saved_regs` holds non-standard config registers preserved across suspend for v1/v2 config cores.
- SDHCI ops variants cover default controllers, BCM2712 power handling, BCM72116 UHS signaling delay programming, BCM7216 clock/reset behavior, and BCM74165B0 command/data reset handling.
- CQHCI integration uses `sdhci_brcmstb_cqhci_ops`, `sdhci_brcmstb_cqhci_irq`, and `sdhci_brcmstb_add_host`.

## Control Flow
Probe matches the devicetree compatible to `brcmstb_match_priv`, enables the optional main clock, initializes an SDHCI platform host with the selected ops, maps CFG registers, parses SDHCI and MMC DT properties, optionally maps BOOT registers for non-removable devices, enables clock gating only when safe for non-removable cards, installs HS400 enhanced-strobe callback when advertised, runs match-specific config initialization, reads and patches capabilities, applies broken-timeout/card-busy policy, optionally adjusts the base clock from `clock-frequency` and `sdio_freq`, then adds the host.

If `supports-cqe` is present, probe marks CQE support, installs the CQHCI-aware IRQ handler into the shared ops, sets MMC CQE caps, calls `sdhci_setup_host`, initializes `cqhci_host`, and finishes with `__sdhci_add_host`.

Suspend saves CFG/BOOT registers when required, disables the base clock, suspends CQHCI if enabled, and delegates to `sdhci_pltfm_suspend`. Resume restores SDHCI, reenables/reprograms the base clock, restores CFG/BOOT registers, and resumes CQHCI.

## Dependencies
The driver depends on `sdhci-pltfm.h`, `sdhci-cqhci.h`, `cqhci.h`, Linux OF matching, clocks, MMIO helpers, bit operations, and iopoll. It relies on the generic SDHCI platform layer for host allocation/removal and basic PM.

## Integration Points
- OF compatibles include BCM2712, BCM7425, BCM74371, BCM7445, BCM72116, BCM7216, and BCM74165B0 variants.
- Device properties `supports-cqe` and `clock-frequency` alter CQHCI setup and base clock capability reporting.
- Non-standard CFG and optional BOOT MMIO resources are resource index 1 and 2.
- CQHCI is exposed through MMC `caps2` (`MMC_CAP2_CQE`, `MMC_CAP2_CQE_DCMD`) and `mmc->cqe_private`.

## Risks
- `supports-cqe` mutates the matched `sdhci_ops` IRQ pointer, and several ops structures are static; shared mutation can affect all instances using the same ops.
- Automatic clock gating is restricted to non-removable devices because voltage-switching SD cards can fail with gated clocks.
- Register save/restore differs by CFG core version; wrong match data can restore the wrong offsets.
- Reset handling differs for BCM74165B0, where command/data reset must be combined with clock-control bits; using generic reset can hang or timeout.
- Base-clock override invalidates presets and depends on a correctly provided `sdio_freq` clock.

## Test and Build Signals
- Build coverage requires Broadcom STB SDHCI, SDHCI platform, OF, clock, and CQHCI support for queue paths.
- Runtime signals include successful mapping of CFG resources, host registration for each compatible, optional CQE initialization, HS400 enhanced-strobe toggling, suspend/resume preserving config registers, and base clock capability updates when `clock-frequency` is present.
- Stress tests should cover CQE on/off, command/data reset timeouts, SD card voltage-switching on clock-gated-capable SoCs, and non-removable eMMC resume.
