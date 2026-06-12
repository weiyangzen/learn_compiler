# Research: sources/linux/arch/arm/mm/proc-v7-bugs.c

## Purpose
Implements ARMv7 CPU vulnerability mitigation setup, primarily for Spectre v2 and Spectre-BHB, including firmware probing, per-CPU hardening function installation, and AUXCR sanity checks.

## Important APIs/Data Structures
- `spectre_v2_get_cpu_fw_mitigation_state()`, `spectre_v2_install_workaround()`, and `cpu_v7_spectre_v2_init()`.
- `spectre_bhb_install_workaround()` and `cpu_v7_spectre_bhb_init()`.
- `DEFINE_PER_CPU(harden_branch_predictor_fn_t, harden_branch_predictor_fn)` and `DEFINE_PER_CPU(bool, spectre_warned)`.
- Public entry points `cpu_v7_ca8_ibe()`, `cpu_v7_ca15_ibe()`, and `cpu_v7_bugs_init()`.

## Control Flow
- Firmware capability probing uses SMCCC `ARCH_FEATURES` when PSCI is available.
- `cpu_v7_spectre_v2_init()` selects a mitigation method from CPU part numbers, may query firmware conduit type, installs the matching hardening function, and updates the global Spectre state.
- `cpu_v7_spectre_bhb_init()` selects loop or BPIALL mitigation by CPU part and updates vectors through `spectre_bhb_update_vectors()`.
- `cpu_v7_ca8_ibe()` and `cpu_v7_ca15_ibe()` first verify required AUXCR IBE bits before enabling the mitigations.

## Dependencies
- SMCCC, SMP/per-CPU infrastructure, CP15 access helpers, CPU ID decoding, Spectre state APIs, and `cpu_do_switch_mm`.
- Optional build features `CONFIG_ARM_PSCI`, `CONFIG_HARDEN_BRANCH_PREDICTOR`, and `CONFIG_HARDEN_BRANCH_HISTORY`.

## Integration Points
- Can replace `cpu_do_switch_mm` with HVC/SMC-hardened variants for firmware-based mitigations.
- Publishes state through `spectre_v2_update_state()` and uses vector rewriting for BHB mitigation.
- Ties directly into CPU-part-specific bring-up code through the exported init entry points.

## Risks
- Mitigation selection is highly CPU-part and firmware-conduit dependent; wrong identification either leaves the system vulnerable or installs an incompatible workaround.
- The AUXCR checks show that firmware cooperation is required on some parts; missing firmware setup degrades security despite successful boot.

## Test/Build Signals
- Behavior changes significantly with the Spectre hardening configs and PSCI availability.
- Runtime evidence is kernel log output naming the selected workaround and correct vulnerability state reporting.
