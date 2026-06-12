# Research: sources/linux/arch/powerpc/kernel/security.c

## Purpose
This file centralizes PowerPC CPU speculation and cache-flush mitigations. It chooses mitigation policy from firmware feature bits, CPU capabilities, and command-line overrides, patches low-level code paths, and exports vulnerability status/debug knobs.

## Important APIs/Data Structures
- Global `powerpc_security_features`: bitmap of firmware-advertised security features.
- Setup functions `setup_barrier_nospec()`, `setup_spectre_v2()`, `setup_stf_barrier()`, `setup_count_cache_flush()`, `setup_rfi_flush()`, `setup_entry_flush()`, and `setup_uaccess_flush()`.
- Status/reporting APIs `cpu_show_meltdown()`, `cpu_show_l1tf()`, `cpu_show_spectre_v1()`, `cpu_show_spectre_v2()`, `cpu_show_spec_store_bypass()`, and `arch_prctl_spec_ctrl_get()`.
- Runtime control state such as `barrier_nospec_enabled`, `count_cache_flush_type`, `link_stack_flush_type`, `stf_barrier`, `rfi_flush`, `entry_flush`, and `uaccess_flush`.
- `uaccess_flush_key`: static key exported for fast-path checks elsewhere.

## Control Flow
- Early parameter handlers such as `nospectre_v1`, `nospectre_v2`, `no_stf_barrier`, `no_rfi_flush`, `no_entry_flush`, `no_uaccess_flush`, and `nopti` record policy overrides before full setup.
- Boot-time setup functions inspect `security_ftr_enabled()` and CPU feature flags to decide whether each mitigation is needed and which implementation variant is available.
- Enabling a mitigation usually means patching branch sites or fixup locations and sometimes synchronizing all CPUs with `on_each_cpu()` so no core runs stale entry code.
- `toggle_branch_cache_flush()` and `update_branch_cache_flush()` patch count-cache and link-stack flush callsites dynamically.
- Debugfs helpers expose writable toggles for several mitigations when `CONFIG_DEBUG_FS` is enabled.

## Dependencies
- Firmware/security feature flags from `asm/security_features.h`.
- Text patching and fixup helpers from low-level assembly support.
- Memblock and cache information for fallback L1D flush buffer allocation.
- Generic device/sysfs/debugfs infrastructure for reporting and toggles.

## Integration Points
- `setup-common.c` calls `setup_barrier_nospec()` and `setup_spectre_v2()` during architecture bring-up.
- Low-level exception, context-switch, KVM guest-exit, and user-access code rely on the patch sites controlled here.
- Generic vulnerability reporting reads the `cpu_show_*` callbacks.
- The generic `prctl` speculation-control interface reaches `arch_prctl_spec_ctrl_get()`.

## Risks
- Runtime code patching across multiple mitigation families is easy to regress and difficult to reason about locally.
- Some mitigations are only partially under software control; command-line disables can still leave firmware-enforced pieces active.
- Fallback L1D flush handling depends on bolted/RMO-safe memory and per-PACA state, so memory layout changes matter.
- Behavior is highly config- and CPU-specific, which increases dead-code risk for rarely tested combinations.

## Test/Build Signals
- Several debugfs files are registered with `device_initcall(...)`.
- Early boot parsing uses multiple `early_param(...)` handlers.
- Practical validation comes from vulnerability strings, debugfs toggles, and successful boot on affected CPUs rather than dedicated tests in this file.
