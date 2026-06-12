# Research: sources/linux/arch/loongarch/kvm/intc/eiointc.c

## Purpose
This file emulates the LoongArch extended I/O interrupt controller (EIOINTC). It tracks enable/state/core mapping tables, exposes IOCSR-mapped register access, optionally exposes a virtual-extension window, and turns EIOINTC IRQs into per-vCPU external interrupt lines.

## Important APIs/Data Structures
Key functions are `eiointc_set_irq()`, `eiointc_update_irq()`, `eiointc_update_sw_coremap()`, the MMIO/IOCSR accessors, and the KVM device hooks `kvm_eiointc_create()`, `kvm_eiointc_destroy()`, `kvm_eiointc_set_attr()`, and `kvm_eiointc_get_attr()`. The central structure is `struct loongarch_eiointc`, which contains `enable`, `isr`, `coreisr`, `coremap`, `sw_coremap`, `ipmap`, `status`, and virtual-feature state.

## Control Flow
Incoming IRQs call `eiointc_set_irq()`, which toggles the global ISR bit and delegates to `eiointc_update_irq()`. That function derives the parent interrupt pin from `ipmap`, resolves the destination CPU from the software core map, updates per-CPU pending bitmaps, and raises or lowers the corresponding `INT_HWI*` line only when transitioning between empty and non-empty pending sets. Register writes can also trigger rerouting by changing enables, clearing `COREISR`, or modifying `COREMAP`.

## Dependencies
The code depends on CPUID-to-vCPU resolution, `kvm_vcpu_ioctl_interrupt()` for actual line delivery, IOCSR bus registration, and bit-scan helpers from `<linux/count_zeros.h>`. It also relies on EIOINTC layout definitions from `<asm/kvm_eiointc.h>`.

## Integration Points
`pch_pic.c` and direct device models call `eiointc_set_irq()` to forward platform IRQs into the guest. `vm.c` treats the presence of an EIOINTC instance as one leg of “irqchip in kernel” support, and userspace can save/restore state through the device attribute groups defined here.

## Risks
Mapping semantics are subtle because the code supports both encoded and bitmask forms for CPU and interrupt-pin routing depending on status bits. Incorrect `ipmap` or `coremap` values can silently reroute interrupts. State restore order matters: the `LOAD_FINISHED` control path recomputes software routing tables after userspace has loaded raw register state.

## Test/Build Signals
The per-vCPU exit counters `eiointc_read_exits` and `eiointc_write_exits` are direct runtime signals. Correct irqchip behavior requires successful creation of both IOCSR windows, proper save/restore via attrs, and correct delivery/remapping of `INT_HWI0..INT_HWI3` style lines.
