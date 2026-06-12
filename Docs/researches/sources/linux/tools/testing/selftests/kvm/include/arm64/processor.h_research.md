# Research: sources/linux/tools/testing/selftests/kvm/include/arm64/processor.h

## Purpose
Defines AArch64 guest CPU support for KVM selftests: register encodings, MMU/page-table constants, exception vectors, descriptor-table hooks, barriers, raw MMIO accessors, and interrupt control helpers.

## Important APIs/data structures
`ARM64_CORE_REG`, `KVM_ARM64_SYS_REG`, `DEFAULT_MAIR_EL1`, TCR/PTE bit macros, `struct ex_regs`, vector IDs, `aarch64_vcpu_setup()`, `aarch64_vcpu_add()`, `vm_install_exception_handler()`, `vm_install_sync_handler()`, and PTE lookup helpers.

## Control flow
Tests use common VM creation, then arch setup installs vector tables and handlers; guest exceptions enter vectors and dispatch through installed handlers. MMIO helpers wrap raw loads/stores with AArch64 ordering barriers.

## Dependencies
Includes `kvm_util.h`, `ucall_common.h`, Linux ARM64 sysreg/ESR/BRK headers, and endian/bit helpers from the kernel headers.

## Integration points
Implements arch contracts consumed by `kvm_util.h` for vCPU setup, exception handling, page-table operations, and guest synchronization.

## Risks
Incorrect TCR/PTE encodings or missing barriers can create silent address-translation or device-ordering failures. Handler vectors are architecture-specific and easy to misuse across EL/current/lower contexts.

## Test/build signals
Builds only for AArch64 selftests with matching kernel UAPI headers; compile failures usually expose renamed sysregs or changed KVM register encodings.
