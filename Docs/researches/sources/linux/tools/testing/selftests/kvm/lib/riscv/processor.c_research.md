# Research: sources/linux/tools/testing/selftests/kvm/lib/riscv/processor.c

## Purpose
This file implements RISC-V-specific KVM selftest processor support. It handles page-table allocation/mapping, SATP setup, vCPU initialization, exception routing, SBI calls, guest-mode discovery, and default irqchip reporting.

## Important APIs/data structures
Important APIs include `__vcpu_has_ext()`, `virt_arch_pgd_alloc()`, `virt_arch_pg_map()`, `addr_arch_gva2gpa()`, `riscv_vcpu_mmu_setup()`, `vcpu_arch_dump()`, `vm_arch_vcpu_add()`, `vcpu_args_set()`, `route_exception()`, vector table setup/install helpers, `guest_get_vcpuid()`, `sbi_ecall()`, `guest_sbi_probe_extension()`, `get_host_sbi_spec_version()`, `riscv64_get_satp_mode()`, and `kvm_arch_has_default_irqchip()`. `struct handlers` maps sync exception codes and a shared interrupt vector to handlers.

## Control flow
Page mapping starts at the root page table level, allocates intermediate page tables when entries are absent, and writes a leaf PTE with permission and valid bits. MMU setup selects SATP mode from the VM mode, verifies the vCPU-supported maximum, and writes SATP with the root PPN. vCPU creation allocates a stack, creates the vCPU, powers it runnable, mirrors host `gp`, sets stack, stores vCPU ID in `sscratch`, and installs a default unexpected-trap vector. Exception routing decodes `scause`, maps interrupts to vector 1/ec 0, dispatches installed handlers, or reports an unhandled exception through ucall.

## Dependencies
The implementation depends on RISC-V KVM register IDs, SATP/PTE constants, SBI definitions, guest mode utilities, generic KVM VM utilities, ucall support, and the exception assembly vector.

## Integration points
Generic KVM VM creation invokes these arch hooks. `guest_modes.c` calls `riscv64_get_satp_mode()` to determine supported modes. RISC-V ucall code interprets selftest SBI exits emitted by `sbi_ecall()` users.

## Risks
`addr_arch_gva2gpa()` follows PTEs without explicitly checking invalid entries at each level, relying on `addr_gpa2hva()` failure for bad addresses. SATP mode selection must track KVM's exposed maximum. Secondary vCPUs depend on `KVM_SET_MP_STATE` HSM behavior.

## Test/build signals
Build requires RISC-V KVM UAPI and CSR/SBI headers. Runtime failures include SATP mode mismatch, KVM register ioctl assertions, unexpected trap exits, or handler table assertions.
