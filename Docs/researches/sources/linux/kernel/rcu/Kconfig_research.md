# Research: sources/linux/kernel/rcu/Kconfig

## Purpose

`Kconfig` defines the main RCU subsystem configuration menu: implementation selection, SRCU flavor, Tasks RCU variants, stall-warning infrastructure, tree fanout tuning, priority boosting, NOCB callback offload, lazy callback invocation, and callback batch timing behavior.

## Important APIs and Data Structures

- Primary implementation symbols: `TREE_RCU`, `PREEMPT_RCU`, and `TINY_RCU`.
- SRCU symbols: `TINY_SRCU`, `TREE_SRCU`, `NEED_SRCU_NMI_SAFE`, and `FORCE_NEED_SRCU_NMI_SAFE`.
- Tasks RCU symbols: `TASKS_RCU_GENERIC`, `TASKS_RCU`, `TASKS_RUDE_RCU`, `TASKS_TRACE_RCU`, and force/testing selectors.
- Tree tuning symbols: `RCU_FANOUT`, `RCU_FANOUT_LEAF`, `RCU_EXPERT`.
- Runtime behavior symbols: `RCU_BOOST`, `RCU_BOOST_DELAY`, `RCU_EXP_KTHREAD`, `RCU_NOCB_CPU`, `RCU_NOCB_CPU_DEFAULT_ALL`, `RCU_NOCB_CPU_CB_BOOST`, `RCU_LAZY`, `RCU_LAZY_DEFAULT_OFF`, and `RCU_DOUBLE_CHECK_CB_TIME`.

## Control Flow

Kconfig defaults select TREE RCU on SMP, PREEMPT RCU under preemptible/RT/dynamic preemption, and TINY RCU on non-preemptible uniprocessor builds. SRCU defaults follow tiny vs tree RCU. Expert-only prompts expose low-level fanout, boosting, NOCB, and forcing options. Several internal symbols are `def_bool` or selected by higher-level needs and are not intended for direct user selection.

## Dependencies

The menu depends on global kernel symbols such as `SMP`, `PREEMPT`, `PREEMPT_RT`, `PREEMPT_DYNAMIC`, `RT_MUTEXES`, `NO_HZ_FULL`, `HAVE_NMI`, `ARCH_HAS_NMI_SAFE_THIS_CPU_OPS`, `ARCH_WANTS_NO_INSTR`, `NR_CPUS`, and IRQ work support.

## Integration Points

The selected symbols drive the RCU Makefile, headers, and implementation files. They also affect boot parameters described in help text, such as `rcu_nocbs`, `rcutree.rcu_nocb_gp_stride`, `rcutree.enable_rcu_lazy`, and `skew_tick`.

## Risks

Many options intentionally trade scalability, latency, power, or safety. Expert fanout values can create lock contention or reduce test coverage. `RCU_NOCB_CPU` and callback boost options alter kthread scheduling behavior. `TASKS_TRACE_RCU_NO_MB` requires careful tracing review. Lazy callbacks can delay reclamation and are limited to offloaded CPUs.

## Test and Build Signals

Build signals include expected object selection for tree/tiny RCU, SRCU, and segmented callback lists. Configuration tests should verify default selections for SMP vs UP, preemptible vs non-preemptible builds, RT defaults, expert prompt visibility, and dependent options disappearing when prerequisites are absent.
