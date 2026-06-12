# Research: sources/linux/tools/testing/selftests/kvm/lib/s390/processor.c

## Purpose
This file implements s390x-specific KVM selftest processor support: DAT page-table allocation and mapping, address translation, vCPU setup, stack/PSW initialization, argument passing, VM dumps, and default irqchip reporting.

## Important APIs/data structures
Important APIs include `virt_arch_pgd_alloc()`, `virt_arch_pg_map()`, `addr_arch_gva2gpa()`, `virt_arch_dump()`, `vcpu_arch_set_entry_point()`, `vm_arch_vcpu_add()`, `vcpu_args_set()`, `vcpu_arch_dump()`, `assert_on_unhandled_exception()`, and `kvm_arch_has_default_irqchip()`. Internal helpers include `virt_alloc_region()`, `virt_dump_ptes()`, and `virt_dump_region()`.

## Control flow
PGD allocation reserves four pages for the top region table and fills them with invalid entries. Mapping walks four levels of region/segment tables based on 11-bit indexes, allocating invalid-filled child tables as needed, then writes the final page table entry. Address translation repeats the walk and asserts entries are valid. vCPU creation allocates a guest stack, creates the vCPU, initializes GPR15 as stack pointer, enables floating-point state, points CR1 at the primary region table, and sets the PSW mask for DAT-enabled 64-bit mode. Entry point setup writes `run->psw_addr`.

## Dependencies
The file depends on s390 page-table constants, KVM register/sregs helpers, generic KVM memory allocation and address translation utilities, and `processor.h`.

## Integration points
Generic VM creation invokes these arch hooks through `kvm_util.c`. s390 ucall extraction and diag helpers rely on the vCPU run state set up here.

## Risks
Only the default `PAGE_SIZE` guest page size is supported. Region allocation uses memslot 0 directly in `virt_alloc_region()`, so memory-region assumptions must match generic VM setup. Unhandled exception assertion is empty, reflecting s390's different exit/diagnostic model.

## Test/build signals
Build requires s390 KVM and processor headers. Runtime failures include unsupported page-size assertions, missing region/page mapping assertions, or KVM register ioctl failures from generic helpers.
