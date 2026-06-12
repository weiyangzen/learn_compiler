# Research: sources/linux/drivers/mmc/host/sdhci-esdhc-imx.c

## Purpose
`sdhci-esdhc-imx.c` is the Freescale/NXP i.MX eSDHC/uSDHC platform driver. It adapts non-standard eSDHC/uSDHC register layout and behavior to the SDHCI core, supports many i.MX/S32 SoC variants, handles manual/standard tuning, HS200/HS400/HS400ES, CQHCI, pinctrl speed states, errata workarounds, runtime/system PM, and board data parsed from devicetree.

## Important APIs and Data Structures
- `struct esdhc_soc_data` records per-SoC flags and quirks; many static instances describe i.MX25/35/51/53, i.MX6 variants, i.MX7, i.MX8, i.MX9x, i.MXRT, and S32 variants.
- `struct esdhc_platform_data` stores board-level CD/WP type, max bus width, delay-line and tuning parameters, strobe DLL target, and saved tuning values.
- `struct pltfm_imx_data` is private host state: pinctrl states, SoC data, board data, three clocks, saved actual clock, card type learned during init, multiblock workaround state, DDR state, and optional PM QoS request.
- `sdhci_esdhc_ops` replaces SDHCI read/write accessors, clock, timeout, RO, bus-width, signaling, reset, IRQ, vendor dump, and hardware reset.
- CQHCI support uses `esdhc_cqhci_ops`, `esdhc_cqhci_irq`, and the shared `sdhci_and_cqhci_reset` helper.

## Control Flow
Probe initializes an SDHCI platform host, selects SoC data from OF match, applies SoC quirks and optional PM QoS, gets and enables `per`, `ipg`, and `ahb` clocks, records the peripheral clock rate, gets pinctrl states, applies uSDHC-specific caps and quirks, clears stale tuning state, installs tuning/init-card callbacks, applies HS400/HS400ES/CQHCI capabilities, parses devicetree board properties, runs hardware initialization, adds the host, configures wakeup capability, and enables runtime PM autosuspend.

Register accessors translate SDHCI operations to eSDHC/uSDHC layout. Examples include remapping present-state bits, faking capabilities1 on older uSDHC, translating vendor DMA error bit 28 to `SDHCI_INT_ADMA_ERROR`, storing transfer mode until command write on legacy eSDHC, using `ESDHC_MIX_CTRL` for uSDHC transfer mode/tuning bits, shifting DMA mode bits in host control, ignoring SDHCI power control, and preserving clocks/card-detect behavior across reset.

Clock setup computes eSDHC pre-divider/divider values, handles DDR predivision, caps clocks for ERR010450 at 1.8 V, waits for card-clock stable/gated states, and forces SDCLK on for uSDHC. Signaling switches DDR/HS400 bits, optional delay lines, strobe DLL programming, feedback clock selection, and pinctrl state.

## Dependencies
The driver depends on `sdhci-cqhci.h`, `sdhci-pltfm.h`, shared `sdhci-esdhc.h` register definitions, `cqhci.h`, OF parsing, pinctrl, clock APIs, runtime PM, PM QoS, GPIO slot helpers, MMC tuning helpers, and SDHCI core internals.

## Integration Points
- OF match table covers `fsl,*-esdhc`, `fsl,*-usdhc`, and `nxp,s32*-usdhc` compatibles with SoC-specific flags.
- Devicetree properties include `fsl,wp-controller`, `wp-gpios`, `fsl,tuning-step`, `fsl,tuning-start-tap`, `fsl,strobe-dll-delay-target`, and `fsl,delay-line`, plus generic MMC properties parsed by `mmc_of_parse`.
- Pinctrl states `state_100mhz` and `state_200mhz` gate advertised UHS/HS modes and are selected on timing changes.
- CQHCI is mapped at `host->ioaddr + ESDHC_CQHCI_ADDR_OFFSET` when the SoC flag advertises it.
- System and runtime PM integrate SDHCI suspend/resume, CQHCI suspend/resume, clock gating, GPIO CD wake, wake IRQs, retuning, and tuning save/restore for powered SDIO cards.

## Risks
- This driver mutates the static `sdhci_esdhc_ops.platform_execute_tuning` based on the probed SoC, which can affect multiple controller instances with different tuning capabilities.
- The register accessor layer is complex; mistakes in shifted fields, W1C interrupt translation, or transfer-mode/command coalescing can cause silent data corruption or hung requests.
- Manual tuning scans delay cells and programs auto-tuning windows; incorrect board tuning properties or missing pinctrl states can disable high-speed modes or destabilize HS200/SDR104.
- HS400 strobe DLL programming requires clock gating and lock polling; failures are warnings, so marginal hardware can continue with unreliable sampling.
- PM paths save/restore tuning only for specific SDIO keep-power wake cases; state-lost SoCs rely on retuning after resume for other cards.
- Runtime suspend disables three clocks and may remove PM QoS; error unwinding on partial runtime resume must keep clocks balanced.

## Test and Build Signals
- Build coverage requires i.MX eSDHC/uSDHC, SDHCI platform, OF, pinctrl, clocks, runtime PM, PM QoS, and CQHCI when enabled.
- Runtime signals include successful host registration for multiple compatibles, legacy eSDHC and uSDHC register access, DMA and PIO transfers, SDIO multiblock workaround, SDR/DDR clock changes, manual/standard tuning, HS200/HS400/HS400ES, hardware reset, CQE enable/disable, and suspend/runtime resume.
- High-value tests include mixed SoC multi-instance probing, 1.8 V clock caps for ERR010450, SDIO wake with keep-power tuning restore, CQHCI resume after runtime reset, card-detect wake, and data-reset while transfer inhibit is asserted.
