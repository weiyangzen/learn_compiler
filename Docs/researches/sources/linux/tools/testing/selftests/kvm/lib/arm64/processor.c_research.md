# Research: sources/linux/tools/testing/selftests/kvm/lib/arm64/processor.c

## Purpose
This file implements ARM64-specific KVM selftest processor support: page-table construction, vCPU initialization, exception routing, guest-mode discovery, SMCCC calls, and default VGIC lifecycle hooks.

## Important APIs/data structures
Important functions include `virt_arch_pgd_alloc()`, `virt_arch_pg_map()`, `addr_arch_gva2gpa()`, `aarch64_vcpu_setup()`, `aarch64_vcpu_add()`, `vm_arch_vcpu_add()`, `vcpu_args_set()`, descriptor-table setup/install helpers, `aarch64_get_supported_page_sizes()`, `smccc_hvc()`, `smccc_smc()`, and arch hooks `kvm_arch_vm_post_create()`, `kvm_arch_vm_finalize_vcpus()`, and `kvm_arch_vm_release()`. The internal `struct handlers` maps vector and ESR exception class to handler functions.

## Control flow
Page mapping computes level indexes based on guest mode, allocates missing tables, and writes leaf PTEs using normal-memory attributes with LPA2-aware address encoding when needed. vCPU setup obtains the preferred target, optionally enables EL2, initializes CPACR/TCR/SCTLR/MAIR/TTBR0/TPIDR, and creates a stack. Exception vectors call `route_exception()`, which decodes ESR for sync vectors, dispatches installed handlers, or emits `UCALL_UNHANDLED`. Startup discovers supported ARM64 page sizes by creating a temporary VM/vCPU and reading `ID_AA64MMFR0_EL1`. VM post-create optionally enables MTE and creates a VGICv3 device, finalized after vCPU creation.

## Dependencies
The file depends on KVM ARM UAPI ioctls/register IDs, ARM64 system register definitions, `guest_modes`, `ucall_common`, VGIC helpers, sparsebit-backed VM state, and GIC availability checks.

## Integration points
Generic VM creation calls these arch hooks through weak overrides in `kvm_util.c`. ARM64 tests use the descriptor-table helpers for exception tests, SMCCC helpers for firmware-call tests, and `test_wants_mte()`/`test_disable_default_vgic()` to alter VM creation behavior.

## Risks
Page-table format differs for LPA2 and 16K pages, so address bit encoding is delicate. Default VGIC creation changes VM shape unless tests opt out. Nested EL2 is gated by an environment variable `NV` and KVM capability state.

## Test/build signals
Build requires ARM64 KVM UAPI, processor definitions, and VGIC support headers. Runtime failures typically appear as KVM register ioctl assertions, unexpected exception ucalls, or page-table mapping assertions.
