# Research: sources/linux/drivers/soc/tegra/ari-tegra186.c

## Purpose
This file registers a Tegra186 panic notifier that reads uncore machine-check state through the ARI/MCE secure monitor interface and prints any bank with a serious error.

## Important APIs/data structures
`bank_names` labels the uncore MCA banks. `read_uncore_mca()` wraps the SMCCC call using `SMC_SIP_INVOKE_MCE | MCE_SMC_READ_MCA`. `tegra186_ari_panic_nb` is the notifier block registered on `panic_notifier_list`.

## Control flow
`tegra186_ari_init()` runs as an early initcall and registers the panic notifier only when the machine is compatible with `nvidia,tegra186`. During panic, `tegra186_ari_panic_handler()` reads the status subindex for each bank. If bit 63 indicates a valid serious error, it reads address, MSC1, and MSC2 subindices and logs them with `pr_crit()`.

## Dependencies
The code depends on ARM SMCCC firmware support, the panic notifier chain, OF machine matching, and the Tegra186 MCE/ARI firmware ABI.

## Integration points
It is built by the Tegra Makefile for `CONFIG_ARCH_TEGRA_186_SOC` and integrates with kernel panic handling rather than normal interrupt paths.

## Risks
The handler runs in panic context, so it must avoid sleeping and tolerate firmware behavior. If the firmware ABI changes or blocks SMCCC calls during panic, diagnostics may be incomplete. The bank list is fixed to the supported Tegra186 uncore banks.

## Test/build signals
Build with `ARCH_TEGRA_186_SOC`. Runtime signal is notifier registration on Tegra186 and, during injected or real machine-check panic, `Machine Check Error in ...` logs with status/address/MSC values.
