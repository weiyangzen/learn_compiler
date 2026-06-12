# Research: sources/linux/arch/x86/include/asm/smp.h

## Purpose
Provides a declaration-heavy architecture header for SMP/CPU-local coordination. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Key structures: `task_struct`, `smp_ops`
- Functions/helpers surfaced here: `set_cpu_sibling_map`, `cpu_disable_common`, `native_smp_prepare_boot_cpu`, `smp_prepare_cpus_common`, `native_smp_prepare_cpus`, `native_smp_cpus_done`, `common_cpu_up`, `native_kick_ap`, `native_cpu_disable`, `play_dead_common`, `wbinvd_on_cpu`, `wbinvd_on_all_cpus`, ...
- Notable macros/constants: `_ASM_X86_SMP_H`, `cpu_physical_id`, `raw_smp_processor_id`, `__smp_processor_id`, `wbinvd_on_cpu`, `nmi_selftest`, `STARTUP_READ_APICID`, `STARTUP_PARALLEL_MASK`
- External variables/state: `smp_ops`, `smpboot_control`, `apic_mmio_base`

## Control Flow
The header exposes entry points such as `set_cpu_sibling_map`, `cpu_disable_common`, `native_smp_prepare_boot_cpu`, `smp_prepare_cpus_common`, `native_smp_prepare_cpus` that other x86 code calls as part of its runtime path. Inline helpers like `smp_send_stop`, `stop_other_cpus`, `smp_prepare_cpus`, `smp_cpus_done`, `__cpu_disable` encode the fast path directly in callers, so control flow is partly compiled into each include site rather than funneled through one C file. Macro definitions such as `_ASM_X86_SMP_H`, `cpu_physical_id`, `raw_smp_processor_id`, `__smp_processor_id` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `linux/cpumask.h`, `linux/thread_info.h`, `asm/cpumask.h`
- Data/type definitions referenced directly: `task_struct`, `smp_ops`
- External state surfaced here: `smp_ops`, `smpboot_control`, `apic_mmio_base`

## Integration Points
- Acts as the call boundary for implementation units that provide `set_cpu_sibling_map`, `cpu_disable_common`, `native_smp_prepare_boot_cpu`, `smp_prepare_cpus_common`.
- Shares global architecture state such as `smp_ops`, `smpboot_control`, `apic_mmio_base` across boot, scheduler, MM, or trap-handling code.
- Its type layouts are consumed across subsystem boundaries; notable structures include `task_struct`, `smp_ops`.

## Risks
- Structure layout changes can silently break assembly, context-save code, firmware handoff, or user/kernel ABI expectations.
- Inline helper changes alter code generation in every translation unit that includes the header, which can complicate review and bisecting.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere smp.h is included.
- Link/build signal: providers and callers of `set_cpu_sibling_map`, `cpu_disable_common`, `native_smp_prepare_boot_cpu`, `smp_prepare_cpus_common` must still agree on prototypes and calling convention.
- Concurrency signal: SMP stress, lockdep, or MM/TLB-heavy workloads are where semantic regressions usually appear.
