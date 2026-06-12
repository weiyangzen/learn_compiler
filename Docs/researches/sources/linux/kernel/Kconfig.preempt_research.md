# Research: sources/linux/kernel/Kconfig.preempt

## Purpose

`Kconfig.preempt` defines the kernel preemption model choices, real-time preemption option, dynamic preemption support, preemption accounting, and scheduler features such as core scheduling and sched_ext.

## Important APIs and Data Structures

- Build symbols: `PREEMPT_NONE_BUILD`, `PREEMPT_VOLUNTARY_BUILD`, and `PREEMPT_BUILD`.
- User-visible preemption choices: `PREEMPT_NONE`, `PREEMPT_VOLUNTARY`, `PREEMPT`, and `PREEMPT_LAZY`.
- Real-time option: `PREEMPT_RT`, plus `PREEMPT_RT_NEEDS_BH_LOCK`.
- Core symbols: `PREEMPT_COUNT`, `PREEMPTION`, and `PREEMPT_DYNAMIC`.
- Scheduler features: `SCHED_CORE` and `SCHED_CLASS_EXT`.

## Control Flow

Kconfig selects a single preemption model from the choice block, defaulting to lazy preemption when supported or otherwise no forced preemption. Selected models set build-time support symbols unless `PREEMPT_DYNAMIC` is enabled. `PREEMPT` and `PREEMPT_LAZY` select `PREEMPT_BUILD`; `PREEMPT_RT` selects `PREEMPTION` directly. `PREEMPTION` selects `PREEMPT_COUNT`.

## Dependencies

The preemption choices depend on architecture support symbols such as `ARCH_NO_PREEMPT`, `ARCH_HAS_PREEMPT_LAZY`, `HAVE_PREEMPT_DYNAMIC`, `HAVE_PREEMPT_DYNAMIC_KEY`, `HAVE_PREEMPT_DYNAMIC_CALL`, and `ARCH_SUPPORTS_RT`. `PREEMPT_RT` is gated by `EXPERT` and excludes `COMPILE_TEST`. Scheduler features depend on SMT, BPF syscall/JIT/BTF, and stacktrace support.

## Integration Points

The selected symbols affect scheduler behavior, lock implementations, interrupt/softirq handling, and build inclusion of preemption hooks. `PREEMPT_DYNAMIC` allows boot-time selection of preemption behavior on capable architectures. `SCHED_CORE` exposes coordinated SMT scheduling through `prctl(PR_SCHED_CORE)`. `SCHED_CLASS_EXT` exposes BPF struct_ops scheduling policies.

## Risks

Preemption choices trade throughput, latency, and locking assumptions. `PREEMPT_RT` changes fundamental lock and interrupt semantics, so code that assumes non-preemptible spinlocked or softirq sections can break. Dynamic preemption reduces the need for multiple kernel flavors but depends on architecture patching support. sched_ext depends on BPF infrastructure and expands scheduler policy surface.

## Test and Build Signals

Build signals include selected preemption symbols and whether lock/unlock inlining changes through `PREEMPTION`. Runtime signals include scheduling latency, lockdep behavior, RT stress results, boot parameter handling for dynamic preemption, `prctl(PR_SCHED_CORE)` behavior, and sched_ext BPF scheduler loading when enabled.
