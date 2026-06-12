# Research: sources/linux/arch/x86/kernel/cpu/tsx.c

## Purpose
This file centralizes Intel TSX policy. It interprets `tsx=` boot parameters, reacts to TAA-related microcode state, programs TSX control MSRs, and keeps kernel capability bits aligned with the chosen policy.

## Important APIs/data structures
- `enum tsx_ctrl_states`: internal policy states for auto, forced on/off, RTM-always-abort, and unsupported hardware.
- `tsx_disable()` / `tsx_enable()`: manipulate `MSR_IA32_TSX_CTRL` to change runtime TSX availability and CPUID enumeration.
- `tsx_clear_cpuid()`: clears TSX exposure using either `MSR_TSX_FORCE_ABORT` or `MSR_IA32_TSX_CTRL` without rewriting feature bits late.
- `tsx_dev_mode_disable()`: disables TSX development mode via `MSR_IA32_MCU_OPT_CTRL` when TAA-mitigated microcode exposes `RTM_ALLOW`.
- `tsx_init()` and `tsx_ap_init()`: boot-CPU and AP policy application.

## Control flow
- Boot parameter parsing via `early_param("tsx", ...)` sets the initial requested policy.
- `tsx_init()` first disables unsafe development mode on vulnerable CPUs, then handles the hard override case where microcode sets `X86_FEATURE_RTM_ALWAYS_ABORT`.
- If the architecture capability MSR advertises TSX control, the code forces `X86_FEATURE_MSR_TSX_CTRL`, resolves `auto` mode based on TAA presence, then enables or disables TSX and synchronizes `X86_FEATURE_RTM`/`X86_FEATURE_HLE`.
- `tsx_ap_init()` reapplies the resolved policy on secondary CPUs during bring-up.

## Dependencies
- CPU bug and feature framework from `linux/cpufeature.h` and `cpu.h`.
- MSR accessors and architectural-capability helpers in `asm/msr.h` and `asm/cpu.h`.
- Boot command-line parsing through `asm/cmdline.h`.

## Integration points
- Interacts with microcode-updated feature reporting and mitigation code for TAA and SRBDS.
- Changes userspace-visible CPUID RTM/HLE bits when the kernel has authoritative control.
- Secondary CPU init must call `tsx_ap_init()` to keep per-CPU MSR state consistent.

## Risks
- Late microcode can change hardware semantics after boot; the file explicitly avoids freely rewriting CPUID state after userspace may already have observed it.
- Some CPUs expose mitigation-related MSRs only after updates, so policy requests can silently become unsupported.
- Incorrect TSX exposure can break userspace transactional code or weaken transient-execution mitigations.

## Test/build signals
- Build-time default policy depends on `CONFIG_X86_INTEL_TSX_MODE_AUTO`, `..._OFF`, or the fallback enable mode.
- Runtime verification comes from CPUID RTM/HLE visibility, MSR state, and behavior of `tsx=` command-line options on vulnerable and non-vulnerable Intel systems.
