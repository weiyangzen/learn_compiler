# Research: sources/linux/arch/mips/kernel/mips-mt-fpaff.c

## Purpose
This file implements MIPS MT-specific affinity wrappers that bias FPU-bound tasks toward CPUs/VPEs with usable FP resources. It replaces the normal sched affinity syscalls with versions that merge user requests with FPU-affinity policy.

## Important APIs/Data Structures
- Global policy state includes `mt_fpu_cpumask`, `fpaff_threshold`, and `mt_fpemul_threshold`.
- `mipsmt_sys_sched_setaffinity()` and `mipsmt_sys_sched_getaffinity()` are the main compat replacements.
- The code inspects `p->thread.user_cpus_allowed` and the thread flag `TIF_FPUBOUND`.

## Control Flow
- `mipsmt_sys_sched_setaffinity()` validates the user mask, resolves the target task, enforces ownership/security checks, records the requested CPU set, and then either intersects it with `mt_fpu_cpumask` for FPU-bound threads or applies it directly.
- After `set_cpus_allowed_ptr()`, it rechecks cpuset constraints and retries if a concurrent cpuset update raced with the operation.
- `mipsmt_sys_sched_getaffinity()` returns the union of the task's stored user request and effective CPU mask, clipped to active CPUs.
- Boot can override the threshold with `fpaff=`; otherwise `mt_fp_affinity_init()` computes a heuristic threshold from `loops_per_jiffy`.

## Dependencies
- Uses scheduler, cpuset, cpumask, and security hooks from the generic kernel.
- Depends on MIPS thread flags and per-thread affinity storage living in the MIPS task/thread structures.

## Integration Points
- Replaces normal affinity syscall behavior on MIPS MT configurations that enable this policy.
- Works with the FPU emulation/accounting code that marks threads `TIF_FPUBOUND`.

## Risks
- The code mirrors generic scheduler syscall logic closely; divergence from upstream scheduler semantics can create subtle permission or cpuset bugs.
- Affinity masking is policy-visible to userspace and may surprise applications if the stored request and effective mask differ.

## Test/Build Signals
- Runtime validation should cover affinity set/get on normal and FPU-bound threads, cpuset races, ownership checks, and the `fpaff=` boot override.
- Build success also depends on matching kernel scheduler/task structure fields used here.
