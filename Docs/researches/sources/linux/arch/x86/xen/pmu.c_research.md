# Research: sources/linux/arch/x86/xen/pmu.c

## Purpose
Implements Xen x86 PMU virtualization glue by classifying PMU MSRs, emulating guest reads and writes against Xen shared PMU state, and routing virtual PMU interrupts into the perf subsystem.

## Important APIs/Data Structures
- Key defined entry points: `xen_pmu_arch_init`, `get_fam15h_addr`, `is_amd_pmu_msr`, `is_intel_pmu_msr`, `xen_intel_pmu_emulate`, `xen_amd_pmu_emulate`, `pmu_msr_chk_emulated`, `xen_amd_read_pmc`.
- Important local or referenced structures include `struct xenpmu`, `struct xen_pmu_data`, `struct xen_pmu_intel_ctxt`, `struct xen_pmu_cntr_pair`, `struct xen_pmu_amd_ctxt`, `struct perf_guest_info_callbacks`, `struct xen_pmu_regs`, `struct pt_regs`.
- Important macros/constants include `XENPMU_IRQ_PROCESSING`, `F15H_NUM_COUNTERS`, `F10H_NUM_COUNTERS`, `MSR_TYPE_COUNTER`, `MSR_TYPE_CTRL`, `MSR_TYPE_GLOBAL`, `MSR_TYPE_ARCH_COUNTER`, `MSR_TYPE_ARCH_CTRL`.

## Control Flow
- The file is organized around these implementation entry points, generally in declaration order: `xen_pmu_arch_init` -> `get_fam15h_addr` -> `is_amd_pmu_msr` -> `is_intel_pmu_msr` -> `xen_intel_pmu_emulate` -> `xen_amd_pmu_emulate` -> `pmu_msr_chk_emulated` -> `xen_amd_read_pmc`.
- Important downstream operations visible in the code include calls such as `DEFINE_PER_CPU`, `get_xenpmu_data`, `this_cpu_ptr`, `get_xenpmu_flags`, `field_offset`, `PMU_GENERAL_NR_MASK`, `PMU_FIXED_NR_MASK`, `MSR_PMC_ALIAS_MASK`, which shows where this file hands work off to lower layers or common kernel helpers.
- There is at least one `switch`-based dispatch path, indicating behavior forks on CPU type, configuration, or opcode/command classes.

## Dependencies
- Direct header dependencies: `linux/types.h`, `linux/interrupt.h`, `asm/msr.h`, `asm/xen/hypercall.h`, `xen/xen.h`, `xen/page.h`, `xen/interface/xen.h`, `xen/interface/vcpu.h`, `xen/interface/xenpmu.h`, `xen-ops.h`.
- The file directly uses Xen hypervisor interfaces such as HYPERVISOR_xenpmu_op.

## Integration Points
- Integration is centered on Xen shared headers and hypervisor ABI definitions, tying this file into the Xen guest support stack.
- Architecture integration is visible through `asm/` headers, which bind this file to Xtensa or x86 low-level contracts such as page tables, traps, atomics, cache handling, or boot ABI.
- Concrete function entry points in this file are the runtime integration surface for neighboring architecture code and generic kernel subsystems.

## Risks
- The implementation depends on Xen hypercall/shared-memory contracts; mismatched expectations can fail at runtime even when compilation succeeds.
- Memory-management and cache/TLB coordination are a risk area because stale translations or incomplete flushes can produce hard-to-reproduce failures.
- Concurrency and interrupt-context assumptions matter here; ordering bugs would likely appear only under SMP or high interrupt pressure.

## Test/Build Signals
- Build success depends on the included architecture and kernel headers resolving cleanly: `linux/types.h`, `linux/interrupt.h`, `asm/msr.h`, `asm/xen/hypercall.h`, `xen/xen.h`, `xen/page.h`.
- The presence of concrete entry points means compile coverage is tied to the surrounding config objects; notable symbols are `xen_pmu_arch_init`, `get_fam15h_addr`, `is_amd_pmu_msr`, `is_intel_pmu_msr`, `xen_intel_pmu_emulate`.
- Compile-time behavior is steered by local macros such as `XENPMU_IRQ_PROCESSING`, `F15H_NUM_COUNTERS`, `F10H_NUM_COUNTERS`, `MSR_TYPE_COUNTER`, `MSR_TYPE_CTRL`.
