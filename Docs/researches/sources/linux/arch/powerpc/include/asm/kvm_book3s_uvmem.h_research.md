# Research: sources/linux/arch/powerpc/include/asm/kvm_book3s_uvmem.h

## Purpose
Defines the ultravisor-backed secure-memory interface used by Book3S KVM when `CONFIG_PPC_UV` is enabled. It abstracts secure guest memory initialization, page in/out, memslot lifecycle hooks, and fallback stubs when ultravisor support is absent.

## Important APIs/Data Structures
Key APIs are `kvmppc_uvmem_init()`, `kvmppc_uvmem_free()`, `kvmppc_uvmem_available()`, memslot helpers (`kvmppc_uvmem_slot_init`, `kvmppc_uvmem_slot_free`, `kvmppc_uvmem_memslot_create`, `kvmppc_uvmem_memslot_delete`), secure-memory hypercall wrappers (`kvmppc_h_svm_page_in`, `kvmppc_h_svm_page_out`, `kvmppc_h_svm_init_start`, `kvmppc_h_svm_init_done`, `kvmppc_h_svm_init_abort`), and page transfer helpers.

## Control Flow
Compile-time control flow is binary: with `CONFIG_PPC_UV`, real functions manage secure guest state; otherwise the header supplies deterministic stubs returning `H_UNSUPPORTED`, `-EFAULT`, or no-op behavior. Runtime users are expected to probe `kvmppc_uvmem_available()` before depending on secure-memory operations.

## Dependencies
Dependencies include KVM memslot types, hypervisor return-code conventions, and secure guest support in the broader Book3S HV stack. The fallback stubs also assume Linux error codes are visible to callers.

## Integration Points
Integration points include secure guest initialization sequencing in `kvm_arch.secure_guest`, memslot creation/deletion hooks, and page migration between host memory and ultravisor-managed backing.

## Risks
Risk lies in feature-detection mistakes: callers that skip availability checks may treat `H_UNSUPPORTED` as a transient failure or silently leave secure-guest state half initialized. Memslot lifecycle coordination is also fragile because secure-memory hooks must stay consistent with normal KVM memory management.

## Test/Build Signals
Build signals are straightforward: compile once with `CONFIG_PPC_UV` enabled and once with it disabled to verify both ABI surfaces. Runtime signals should include secure guest initialization success/failure paths, page-in/page-out behavior, and memslot teardown coverage.
