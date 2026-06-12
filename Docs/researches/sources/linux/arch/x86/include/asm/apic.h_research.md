# Research: sources/linux/arch/x86/include/asm/apic.h

## Purpose
Defines the main x86 local-APIC interface, mixing configuration state, APIC access primitives, interrupt-delivery helpers, and topology registration hooks behind `CONFIG_X86_LOCAL_APIC` and `CONFIG_X86_X2APIC` feature gates.

## Important APIs/Data Structures
Key callable interfaces: `x86_32_probe_apic`, `native_apic_icr_write`, `native_apic_icr_read`, `enable_IR_x2apic`, `lapic_get_maxlvt`, `clear_local_APIC`, `disconnect_bsp_APIC`, `disable_local_APIC`, `apic_soft_disable`, `lapic_shutdown`. Important types or enums: `apic_intr_mode_id`, `irq_data`, `apic`, `cpumask`, `apic_override`, `msi_msg`, `irq_cfg`. Notable macros/constants: `_ASM_X86_APIC_H`, `ARCH_APICTIMER_STOPS_ON_C3`, `APIC_EXTNMI_BSP`, `APIC_EXTNMI_ALL`, `APIC_EXTNMI_NONE`, `APIC_QUIET`, `APIC_VERBOSE`, `APIC_DEBUG`, `apic_printk`, `apic_pr_verbose`, `apic_pr_debug`, `apic_pr_debug_cont`.

## Control Flow
Control flow is mostly compile-time dispatch. Callers use the exported helpers to probe, map, initialize, enable, and later shut down LAPIC state. Inline accessors choose MMIO or MSR-style register access, while no-op fallbacks keep non-APIC builds linkable.

## Dependencies
Direct dependencies are `linux/cpumask.h`, `linux/static_call.h`, `asm/alternative.h`, `asm/cpufeature.h`, `asm/apicdef.h`, `linux/atomic.h`, `asm/fixmap.h`, `asm/mpspec.h`, `asm/msr.h`, `asm/hardirq.h`. These headers provide the types, config knobs, compiler barriers, or adjacent architecture facilities that this interface builds on. The dependency fan-in is larger than the sample shown here (13 includes total).

## Integration Points
Integration happens through inlining or external implementation of the declared helpers. Any x86 code that needs local APIC and interrupt-routing support includes this header and then calls or expands the exported names directly.

## Risks
The header exposes raw interrupt-controller operations, so misuse can misroute IPIs, break timer calibration, or leave BSP/AP topology inconsistent. The heavy config gating also means behavior diverges sharply across 32-bit, 64-bit, xAPIC, and x2APIC builds.

## Test/Build Signals
Relevant signals are compile-time coupling to 13 include(s), 49 declared or inline API surface(s), 28 macro/constant definition(s), header size of about 628 line(s). In practice, confidence comes from successful architecture builds that include this header and from any subsystem tests that execute the exposed paths.
