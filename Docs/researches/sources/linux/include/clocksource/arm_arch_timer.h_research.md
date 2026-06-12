# Research: sources/linux/include/clocksource/arm_arch_timer.h

## Purpose
Declares the shared ARM architectural timer interface, register and interrupt identifiers, user-access feature bits, memory-mapped timer frame data, and KVM timer metadata.

## Important APIs/Data Structures
Important macros/constants include `__CLKSOURCE_ARM_ARCH_TIMER_H`, `ARCH_TIMER_CTRL_ENABLE`, `ARCH_TIMER_CTRL_IT_MASK`, `ARCH_TIMER_CTRL_IT_STAT`, `CNTHCTL_EL1PCTEN`, `CNTHCTL_EL1PCEN`, `CNTHCTL_EVNTEN`, `CNTHCTL_EVNTDIR`, `CNTHCTL_EVNTI`, `CNTHCTL_ECV`, `CNTHCTL_EL1TVT`, `CNTHCTL_EL1TVCT`, `CNTHCTL_EL1NVPCT`, `CNTHCTL_EL1NVVCT`. Important data structures/types include `arch_timer_reg`, `arch_timer_ppi_nr`, `arch_timer_spi_nr`, `arch_timer_kvm_info`, `arch_timer_mem_frame`, `arch_timer_mem`. Important callable APIs include `arch_timer_get_rate`, `u64`, `arch_timer_get_kvm_info`, `arch_timer_evtstrm_available`, `arch_timer_read_counter`.

## Control Flow
With `CONFIG_ARM_ARCH_TIMER`, callers use external implementations for rate discovery, counter reads, KVM info, and event-stream availability. Without it, inline stubs return neutral values so dependent code can compile out functionality.

## Dependencies
Direct includes are `linux/bitops.h`, `linux/timecounter.h`, `linux/types.h`. Configuration-sensitive paths mention `CONFIG_ARM_ARCH_TIMER`.

## Integration Points
Consumed by ARM/arm64 clocksource, clockevent, KVM, vDSO, and firmware/DT/ACPI timer setup code.

## Risks
Wrong feature bits or interrupt numbering can break timer interrupts, user counter access, virtualization offsets, or event-stream behavior. Stub callers must tolerate zero rate and false availability.

## Test/Build Signals
Build both enabled and disabled configs; runtime signals include monotonic counter reads, working scheduler ticks, KVM guest timers, and stable vDSO clock access.
