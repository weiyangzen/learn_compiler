# Research: sources/linux/drivers/mmc/host/sdhci-msm.c

## Purpose

This file implements Qualcomm MSM SDHCI support. It layers Qualcomm-specific register layouts, clock and OPP programming, DLL tuning/calibration, regulator and power-interrupt handshakes, runtime PM, Command Queue Engine support, and optional Qualcomm Inline Crypto Engine integration on top of the common SDHCI core.

## Important APIs and Data Structures

- `struct sdhci_msm_offset` describes variant-specific vendor register offsets.
- `struct sdhci_msm_variant_ops` and `struct sdhci_msm_variant_info` distinguish older MCI register space from v5 controllers where vendor registers live in the SDHCI MMIO region.
- `struct sdhci_msm_host` is the private state: clocks, optional MCI core mapping, power IRQ state, tuning state, DLL configuration, regulator voltage capabilities, CQE/ICE state, and variant metadata.
- `sdhci_msm_ops` overrides reset, clocking, UHS signaling, register writes, IRQ dispatch, timeout handling, vendor dumps, and power behavior.
- `sdhci_msm_cqhci_ops` integrates CQE enable/disable with SDHCI and optional ICE setup.

## Control Flow

Probe uses `sdhci_pltfm_init()`, parses MMC and SDHCI OF properties, selects variant data from compatible strings, performs an optional GCC reset, enables the bus clock, obtains `iface`, `core`, `cal`, `sleep`, and optional `xo` clocks, installs OPP/interconnect rate handling, maps the legacy core register block when required, resets vendor-spec state, detects core major/minor revisions, adjusts capabilities, registers regulators, drains pending power IRQ state, requests the named `pwr_irq`, enables runtime PM, installs MMC host callbacks for voltage switching and tuning, then adds either CQE or legacy SDHCI host support.

Clock changes avoid the SDHCI internal divider. `sdhci_msm_set_clock()` selects default or HS400 vendor clock mode, sets the core clock via OPP at either requested rate or doubled DDR/HS400 rate, records the achieved actual card clock, then enables SDHCI clock bits.

Tuning initializes the CM DLL, tries all 16 phases with `mmc_send_tuning()`, merges wraparound windows, selects the three-quarter point of the best window, and saves that phase. HS400 calibration reinitializes/restores DLL state and then uses either CDCLP533 or CM DLL SDC4 calibration depending on core revision and enhanced strobe.

Register write wrappers intercept `HOST_CONTROL2`, `SOFTWARE_RESET`, `POWER_CONTROL`, `TRANSFER_MODE`, and `COMMAND` writes. They derive power request types, clear a wait flag, issue the relaxed write, and wait for the threaded power IRQ to confirm bus or IO-level transitions.

Runtime suspend marks the host suspended, drops OPP rate, disables clocks, and suspends ICE. Runtime resume reenables clocks, restores SDR DLL config for selected variants, restores OPP rate, resumes ICE, and clears the suspended flag.

## Dependencies

The driver depends on SDHCI platform helpers, CQHCI, MMC core, runtime PM, clocks, OPP/interconnect APIs, regulators, pinctrl PM states, reset controls, OF matching, and optional `CONFIG_MMC_CRYPTO` Qualcomm ICE helpers. It calls common SDHCI helpers such as `sdhci_add_host()`, `sdhci_setup_host()`, `__sdhci_add_host()`, `sdhci_cqe_irq()`, and `sdhci_and_cqhci_reset()`.

## Integration Points

OF compatible strings include `qcom,sdhci-msm-v4`, `qcom,sdhci-msm-v5`, `qcom,sdm670-sdhci`, `qcom,sdm845-sdhci`, and `qcom,sc7180-sdhci`. Device tree can provide `qcom,ddr-config`, `qcom,dll-config`, `supports-cqe`, `pwr_irq`, named clocks, OPP tables, interconnect paths, regulators, and reset controls. MMC integration occurs through `mmc_host_ops.execute_tuning`, `start_signal_voltage_switch`, and, with crypto, a custom request path.

## Risks

The file has many hardware-revision branches; incorrect compatible data can select the wrong offset map or DLL path. Power sequencing depends on an external threaded power IRQ and can wait up to five seconds per request before warning. Clock-rate rounding above the requested rate is only warned about, so overclocking remains possible. CQE temporarily changes descriptor sizes, which is sensitive to DMA mode. The runtime-resume path returns immediately on DLL restore or ICE errors after clocks are enabled, so callers must handle partial resume failures.

## Test and Build Signals

There is no in-file unit test. Useful build signals are compilation with and without `CONFIG_MMC_CRYPTO` and with CQHCI support. Runtime logs expose host/core version, overclock warnings, DLL lock/calibration failures, power IRQ timeouts, CQE initialization success, and vendor register dumps through the SDHCI dump callback. Functional validation should cover legacy SDHCI, CQE, HS200/HS400 tuning, voltage switching, suspend/resume, and crypto request paths.
