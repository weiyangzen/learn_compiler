# Research: sources/linux/arch/arm64/kernel/fpsimd.c

## Purpose
Implements arm64 floating-point and vector state management for user and kernel contexts, covering classic FPSIMD plus optional SVE, SME, SME2, FA64, and EFI/runtime call preservation. The file is the architecture side of lazy restore, exception handling, per-task vector-length policy, and kernel-mode NEON usage.

## Important APIs/Data Structures
Key state objects are `DEFINE_PER_CPU(struct cpu_fp_state, fpsimd_last_state)`, `vl_info[]`, and per-thread fields such as `thread.uw.fpsimd_state`, `thread.sve_state`, `thread.sme_state`, `thread.fp_type`, `thread.svcr`, and vector-length slots. Important entry points include `fpsimd_thread_switch()`, `fpsimd_restore_current_state()`, `fpsimd_save_and_flush_cpu_state()`, `kernel_neon_begin()/kernel_neon_end()`, `do_fpsimd_exc()`, `do_sve_acc()`, `do_sme_acc()`, `task_get_vl()`, and the CPU capability hooks `cpu_enable_fpsimd()`, `cpu_enable_sve()`, `cpu_enable_sme()`.

## Control Flow
The core control path is lazy ownership tracking: context switch saves live state, updates `TIF_FOREIGN_FPSTATE`, and defers restore until return-to-user. `task_fpsimd_load()` reconstructs either FPSIMD or full SVE/SME state based on `thread.fp_type` and task flags. `fpsimd_save_user_state()` snapshots the currently bound CPU state, including SME ZA/SVCR and optional FPMR. Kernel SIMD users call `kernel_neon_begin()` to force-save task state, invalidate CPU ownership, and later `kernel_neon_end()` to release or restore nested softirq use. Fault handlers either signal unsupported access, bind fresh vector state, or raise `SIGFPE`.

## Dependencies
Depends on arm64 feature detection (`cpufeature`, `simd`, `virt`), low-level register save/restore helpers from `asm/fpsimd.h` and `asm/simd.h`, scheduler thread flags, CPU PM/hotplug notifiers, and signal/ptrace plumbing. SME/SVE behavior is heavily gated by `CONFIG_ARM64_SVE`, `CONFIG_ARM64_SME`, `CONFIG_KERNEL_MODE_NEON`, `CONFIG_EFI`, and RT-vs-non-RT preemption rules.

## Integration Points
Integrates with task switching, return-to-user paths, syscall vector-state discard semantics, KVM/VMM ownership of FP state, CPU suspend/resume, CPU hotplug, sysctl/default VL setup, and EFI runtime services. The file also exposes architecture hooks consumed by signal handling and any in-kernel code that uses NEON/FPSIMD explicitly.

## Risks
This file is correctness-critical because stale ownership bookkeeping can corrupt user register state across tasks or CPUs. RT vs softirq handling, SME streaming-mode overrides, and nested kernel SIMD usage are subtle. Any mismatch between live VL, saved format, and `thread.fp_type` leads to silent corruption or forced task kill. EFI fallback from hardirq/NMI is intentionally lossy and assumes the task is no longer recoverable.

## Test/Build Signals
Build/feature signals are the many `CONFIG_ARM64_*` gates plus `core_initcall(fpsimd_init)`. Runtime diagnostics include notices for missing FP/ASIMD support, sysctl setup for SVE/SME defaults, CPU PM notifier registration, and hotplug state registration. The code contains many `WARN_ON*` checks that serve as internal invariants rather than formal tests.
