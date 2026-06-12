# Research: sources/linux/include/kvm/arm_arch_timer.h

## Purpose
This header defines ARM KVM architectural timer state, helpers, and operations for virtual and physical timers exposed to guests.

## Important APIs/Data Structures
It defines timer IDs in `enum kvm_arch_timers`, register selectors in `enum kvm_arch_timer_regs`, offset tracking in `struct arch_timer_offset`, VM-wide data in `struct arch_timer_vm_data`, per-timer state in `struct arch_timer_context`, and per-vCPU state in `struct arch_timer_cpu`. APIs cover hyp init, vCPU init/reset/load/put/terminate, user attributes, sysreg read/write, and CPU hotplug callbacks.

## Control Flow
VM initialization sets timer offsets and PPIs. vCPU initialization creates timer contexts. On vCPU entry/exit, KVM loads or puts hardware timer state, synchronizes nested/user state, updates run notifications, and uses background hrtimers when the guest is not running. Offset helpers combine VM and vCPU offsets and write VM offsets through `WRITE_ONCE()`.

## Dependencies
The header depends on clocksource/hrtimer APIs, ARM64 capabilities such as VHE and ECV CNTPOFF, KVM vCPU/VM architecture state, and GICv5 hardware IRQ field helpers.

## Integration Points
It integrates with KVM run loops, user `KVM_DEVICE_ATTR` timer controls, VGIC PPI assignment, tracing via timer getter helpers, and CPU hotplug.

## Risks
Timer offset handling is subtle with nested virtualization, broken CNTVOFF, VHE/CNTPOFF differences, and GICv5 PPI encoding. Incorrect loaded-state tracking can lose guest timer state.

## Test/Build Signals
Relevant signals include KVM selftests for timer attributes, guest timer interrupts, migration/nested timer state, and builds with/without GICv5 and ARM64 capability support.
