# Research: sources/linux/arch/arm64/kernel/cpuinfo.c

## Purpose
This file records raw per-CPU architectural identity state and exposes a user- and admin-readable view of it. It populates the `cpu_data` snapshots used by `cpufeature.c`, formats `/proc/cpuinfo`, and creates per-CPU sysfs register views under CPU devices.

## Important APIs and Data Structures
- `DEFINE_PER_CPU(struct cpuinfo_arm64, cpu_data)` and `boot_cpu_data`: persistent storage for raw CPU register snapshots.
- `hwcap_str[]`, `compat_hwcap_str[]`, `compat_hwcap2_str[]`: string tables used when formatting feature lines for `/proc/cpuinfo`.
- `c_show()`, `c_start()`, `c_next()`, `c_stop()`: `seq_file` implementation for `/proc/cpuinfo`.
- `CPUREGS_ATTR_RO(...)` and the `cpuregs_*_group` definitions: sysfs plumbing for exposing key ID registers through `cpuX/regs/identification`.
- `cpuinfo_detect_icache_policy()`: interprets `CTR_EL0` and sets global I-cache aliasing flags.
- `__cpuinfo_store_cpu()` / `__cpuinfo_store_cpu_32bit()`: raw register collection helpers.
- `cpuinfo_store_boot_cpu()` and `cpuinfo_store_cpu()`: public entry points that bridge raw snapshots into `cpufeature.c` initialization and update logic.

## Control Flow
During boot, `cpuinfo_store_boot_cpu()` snapshots CPU0 into `cpu_data[0]`, copies that into `boot_cpu_data`, and immediately calls `init_cpu_features()` in `cpufeature.c` to seed the sanitized feature model. When later CPUs start, `cpuinfo_store_cpu()` refreshes that CPU's `cpu_data` entry and passes the new snapshot plus the boot snapshot to `update_cpu_features()`.

For userspace reporting, `/proc/cpuinfo` walks `cpu_online_mask` via the `seq_operations`. `c_show()` prints per-CPU identity fields and derives the feature string either from compat HWCAP bitmaps or from `cpu_have_feature()` queries into the cpufeature subsystem. The output is intentionally shaped to match userland expectations such as glibc scanning `processor` lines.

Separately, `cpuinfo_regs_init()` prepares a `kobject` inside every possible `cpu_data` record and registers hotplug callbacks. `cpuid_cpu_online()` attaches `regs/identification` sysfs groups to the CPU device when a CPU appears, while `cpuid_cpu_offline()` removes them again.

## Dependencies
- Uses cpufeature helpers such as `cpu_have_feature()`, `init_cpu_features()`, and `update_cpu_features()`.
- Reads timer and cache properties through `arch_timer_get_cntfrq()`, `read_cpuid_*()`, and cache macros from arch headers.
- Relies on `seq_file`, kobject/sysfs, and CPU hotplug state registration from the generic kernel.
- Includes compat and SME-specific branches guarded by `CONFIG_COMPAT` and `CONFIG_ARM64_SME`.

## Integration Points
- Primary producer of raw CPU register data for `cpufeature.c`.
- `/proc/cpuinfo` exposure reflects capability decisions finalized in `cpufeature.c`, so it is part of the userspace ABI surface.
- The global `__icache_flags` influences cache-maintenance decisions elsewhere in arm64 code.
- Sysfs `cpuX/regs/identification` provides debugging and inventory hooks for tooling and operators.

## Risks
- The file mixes raw hardware state collection with sanitized feature reporting. Confusing the two would break heterogenous CPU handling.
- `/proc/cpuinfo` feature text is ABI-adjacent even if auxv HWCAPs are the authoritative interface; removing or renaming strings can still break consumers.
- Sysfs exposure is conditional on CPU device existence and hotplug callbacks; failures in those paths reduce observability rather than crashing the system.
- The I-cache policy logic assumes VIPT/non-PIPT should be treated conservatively as aliasing, which is safe but may over-approximate.

## Test/Build Signals
- `device_initcall(cpuinfo_regs_init)` shows the sysfs layer comes up after CPU device infrastructure.
- `CONFIG_COMPAT` and `CONFIG_ARM64_SME` change both collected registers and exposed sysfs groups.
- Runtime health signals include the `Detected %s I-cache` boot log and hotplug callback error logging from `cpuinfo_regs_init()`.
- No explicit test hooks are present; useful validation paths are `/proc/cpuinfo`, `sysfs` CPU register files, and successful secondary CPU bring-up without feature mismatch warnings.
