# Research: sources/linux/arch/loongarch/kvm/intc/ipi.c

## Purpose
This file emulates the LoongArch IPI/IOCSR block, including status bits, enable bits, per-vCPU mailbox buffers, and command registers for direct send, mailbox send, and arbitrary IOCSR writes.

## Important APIs/Data Structures
Core helpers are `ipi_set()`, `ipi_clear()`, `ipi_send()`, `mail_send()`, `send_ipi_data()`, `any_send()`, and the IOCSR accessors `loongarch_ipi_readl()`/`loongarch_ipi_writel()`. Device setup is handled by `kvm_ipi_create()`, `kvm_ipi_destroy()`, `kvm_ipi_get_attr()`, and `kvm_ipi_set_attr()`. The state lives in `struct loongarch_ipi` and each vCPU’s `arch.ipi_state`.

## Control Flow
Writes to IOCSR offsets dispatch based on the register: enable/status state changes are local, `IOCSR_IPI_SET` and `IOCSR_IPI_CLEAR` manipulate local pending bits and raise/lower the guest IPI line, `IOCSR_IPI_SEND` targets another CPU’s status bits, `IOCSR_MAIL_SEND` updates a target mailbox word with optional byte masks, and `IOCSR_ANY_SEND` proxies a 4-byte IOCSR bus write to another vCPU. Reads expose current status, enable, and mailbox data.

## Dependencies
It depends on vCPU lookup by CPUID or ID, KVM IOCSR bus registration, SRCU-protected bus access for proxied IOCSR transactions, and `kvm_vcpu_ioctl_interrupt()` for delivering `LARCH_INT_IPI`. Register offsets and semantics come from `<asm/kvm_ipi.h>`.

## Integration Points
`main.c` registers this device globally during KVM initialization, `vm.c` uses its presence to decide whether an in-kernel irqchip is complete, and `interrupt.c` eventually reflects IPI lines into guest CSR state. Userspace can snapshot or seed per-vCPU register state through the device attribute interface.

## Risks
The data path mixes local vCPU status state, CPUID lookup, and IOCSR bus proxying, so incorrect CPUID setup or bus registration can break multi-vCPU signaling. Byte-mask semantics in mailbox/ANY_SEND handling are architecture-specific and easy to misapply during migration or userspace emulation.

## Test/Build Signals
`ipi_read_exits` and `ipi_write_exits` are direct runtime counters. Correct behavior is validated by inter-vCPU interrupt delivery, mailbox state visibility, and successful registration of the IOCSR device window at `IOCSR_IPI_BASE`.
