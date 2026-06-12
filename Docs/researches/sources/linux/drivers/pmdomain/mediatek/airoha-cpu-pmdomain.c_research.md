# Research: sources/linux/drivers/pmdomain/mediatek/airoha-cpu-pmdomain.c

## Purpose
This platform driver exposes an Airoha CPU performance-control firmware interface as both a generic PM domain and a simple read-only CPU clock provider. ATF handles actual CPU frequency and power changes through SMCCC SMC calls.

## Important APIs/Data Structures
`struct airoha_cpu_pmdomain_priv` embeds one `clk_hw` and one `generic_pm_domain`. The clock ops implement `.recalc_rate`, `.is_enabled`, and `.determine_rate`; the genpd implements `.set_performance_state`. Firmware calls use `arm_smccc_1_1_invoke()` with `AIROHA_SIP_AVS_HANDLE`, `AIROHA_AVS_OP_GET_FREQ`, and `AIROHA_AVS_OP_FREQ_DYN_ADJ`.

## Control Flow
Probe allocates private state, registers a no-cache clock named `cpu`, adds it as an OF clock provider, initializes an always-on PM domain named `cpu_pd`, and registers it as a simple genpd provider. Clock rate reads invoke firmware and convert returned MHz to Hz. Performance-state changes invoke firmware with the requested state and treat BIT(0) in the return value as failure. Remove deletes the genpd provider and removes the genpd.

## Dependencies
The driver depends on platform DT compatible `airoha,en7581-cpufreq`, `HAVE_ARM_SMCCC`, genpd, common clock provider APIs, and firmware implementing the AVS SMC ABI. The Kconfig symbol may be modular.

## Integration Points
CPUFreq can consume the registered clock while devices can use the PM-domain provider for performance states. The OF node is both the clock provider and PM-domain provider, so binding consistency is central.

## Risks
The firmware ABI is not self-describing: wrong opcodes or return semantics break frequency and performance behavior. `.determine_rate` returns success without modifying the request, so the clock is effectively observe-only. The SMC frequency return is cast through `int`, which assumes firmware returns a sane MHz value. The domain is always-on, so this driver does not implement CPU power gating.

## Test/Build Signals
Compile with `CONFIG_AIROHA_CPU_PM_DOMAIN` and SMCCC enabled. Runtime signals are successful probe, a usable `cpu` clock whose rate tracks firmware, successful `set_performance_state()` calls, and no provider registration or genpd removal errors.
