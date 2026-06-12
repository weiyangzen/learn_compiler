# Research: sources/linux/arch/arm64/kernel/proton-pack.c

## Purpose
- Implements arm64 detection, reporting, and enablement logic for Spectre v1/v2/v3a/v4 and Spectre-BHB mitigations.
- Bridges CPU feature discovery, firmware SMCCC workarounds, vector patching, and per-task speculation-control policy.

## Important APIs/Data Structures
- Global mitigation states: `spectre_v2_state`, `spectre_v4_state`, `spectre_bhb_state`.
- Reporting APIs exported via sysfs-style helpers: `cpu_show_spectre_v1()`, `cpu_show_spectre_v2()`, `cpu_show_spec_store_bypass()`.
- Enablement hooks: `spectre_v2_enable_mitigation()`, `spectre_v3a_enable_mitigation()`, `spectre_v4_enable_mitigation()`, `spectre_bhb_enable_mitigation()`.
- User policy path: `arch_prctl_spec_ctrl_set()` / `arch_prctl_spec_ctrl_get()` for Speculative Store Bypass.
- Alternative patch callbacks such as `spectre_v4_patch_fw_mitigation_enable()`, `smccc_patch_fw_mitigation_conduit()`, and BHB patch helpers.

## Control Flow
- Detection first determines whether hardware is safe, safelisted, or needs firmware/software mitigation, then `update_mitigation_state()` monotonically raises the global state during CPU bring-up.
- Spectre v2 chooses between safe-list, CSV2, firmware workaround 1, or CPU-specific branch hardening callbacks and records per-CPU hardening metadata.
- Spectre v4 merges hardware SSBS support, firmware workaround 2, boot parameters, and per-task prctl state to decide both kernel entry/exit behavior and task `pstate` updates.
- Spectre-BHB evaluates CSV2.3, ECBHB/ClearBHB support, CPU-specific loop counts, or firmware workaround 3, then patches vectors and alternative sequences accordingly.

## Dependencies
- Depends on SMCCC conduit support, CPU ID/register decoding, vector management, alternative patching, ptrace-visible task flags, and the speculation-control generic interfaces.
- Interacts with `process.c` for per-task SSBS handling and context switch state.

## Integration Points
- Runs during arm64 capability detection and later informs `/sys` reporting, prctl behavior, vector selection, and eBPF safety warnings.
- Coordinates with hypervisor vector handling and firmware calls, so it spans EL0/EL1/EL2-facing mitigation layers.

## Risks
- Mixed-CPU systems are explicitly difficult here; late CPU onlining and heterogeneous mitigation capabilities can invalidate simpler assumptions.
- Alternative patching and vector swapping are correctness-critical because mitigation code runs on exception entry paths.
- The file mixes global policy, per-CPU state, and per-task state; regressions can be security-sensitive and hard to localize.

## Test/Build Signals
- Config options such as `CONFIG_MITIGATE_SPECTRE_BRANCH_HISTORY` and runtime command-line parameters (`nospectre_v2`, `ssbd=`, `nospectre_bhb`) materially change behavior.
- Observable signals include sysfs mitigation strings, prctl return values, warnings about unprivileged eBPF, and CPU capability enablement during boot.

