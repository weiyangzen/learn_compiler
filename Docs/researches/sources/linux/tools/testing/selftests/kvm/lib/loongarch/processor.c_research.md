# Research: sources/linux/tools/testing/selftests/kvm/lib/loongarch/processor.c

## Purpose
This file implements LoongArch-specific KVM selftest processor support: page-table construction, virtual-to-physical translation, vCPU CSR/register setup, exception routing, handler installation, and guest argument passing.

## Important APIs/data structures
Important globals are `invalid_pgtable[4]` and `exception_handlers`. Key APIs include `virt_arch_pgd_alloc()`, `virt_arch_pg_map()`, `addr_arch_gva2gpa()`, `virt_arch_dump()`, `assert_on_unhandled_exception()`, `route_exception()`, descriptor table initialization and handler installation, `guest_get_vcpuid()`, `vcpu_args_set()`, `loongarch_vcpu_setup()`, `vm_arch_vcpu_add()`, and `vcpu_arch_set_entry_point()`.

## Control flow
Page-table setup creates a chain of invalid-filled tables so missing entries point to level-specific invalid tables. Mapping walks from PGD down to leaf, allocating child tables on demand and writing leaf PTEs with present/read/write/cache/user bits. vCPU setup validates the guest mode, mirrors CPUCFG6, configures CRMD/PRMD/EUEN/ASID/timer, programs page-walk control CSRs, installs PGD and exception vectors, allocates an exception stack, configures TLB page size state, and records vCPU ID in CPUID/TMID. Exceptions decode `ESTAT`, dispatch installed handlers, or send `UCALL_UNHANDLED`.

## Dependencies
The file depends on LoongArch KVM register IDs, CSR helpers, page-table constants, `kvm_util.h`, `processor.h`, `pmu.h`, and `ucall_common.h`.

## Integration points
Generic VM creation calls `vm_arch_vcpu_add()` and `vcpu_arch_set_entry_point()` through the KVM utility layer. The exception assembly file calls `route_exception()`. LoongArch tests use the descriptor-table helpers to install custom exception handlers.

## Risks
The page-table dump recursion appears to decrement `level` in the recursive call expression, which could make debug output fragile. CSR setup must match the page-table shape and guest mode exactly. Only 16K LoongArch guest modes listed in the switch are accepted.

## Test/build signals
Build requires LoongArch KVM UAPI and CSR definitions. Runtime failures include unmapped GVA assertions, unknown guest mode failures, or `UCALL_UNHANDLED` with PC/ESTAT/BADV details.
