# Research: sources/linux/arch/x86/kvm/vmx/sgx.c

## Purpose
Virtualizes SGX ENCLS behavior for VMX guests, primarily by intercepting and emulating `ECREATE`/`EINIT`, enforcing guest CPUID/launch-control policy, translating guest addresses, and programming the VMCS ENCLS exiting bitmap.

## Important APIs/Data Structures
- `handle_encls()`: top-level ENCLS exit handler.
- `handle_encls_ecreate()`, `handle_encls_einit()`: emulation of SGX enclave creation and initialization.
- `sgx_get_encls_gva()`, `sgx_gva_to_gpa()`, `sgx_gpa_to_hva()`: layered address translation helpers.
- `setup_default_sgx_lepubkeyhash()`, `vcpu_setup_sgx_lepubkeyhash()`: launch key hash initialization.
- `vmx_write_encls_bitmap()`: computes hardware interception policy for ENCLS leaves.
- Uses SGX data structures such as `struct sgx_pageinfo` and `struct sgx_secs`.

## Control Flow
- `handle_encls()` first validates global SGX enablement, guest CPUID exposure, BIOS-style feature control, paging mode, and whether the specific leaf should exist.
- `ECREATE` flows through deep-copy translation of `PAGEINFO`, `SECINFO`, `SECS`, and contents pages, then `__handle_encls_ecreate()` enforces provisioning, CPUID-derived `MISCSELECT`/`ATTRIBUTES`/`XFRM`, and max-enclave-size policy before calling `sgx_virt_ecreate()`.
- `EINIT` translates `SIGSTRUCT`, `SECS`, and `TOKEN`, invokes `sgx_virt_einit()`, then updates guest flags and `RAX`.
- Faults are converted into guest-visible `#PF`/`#GP`/`#UD` or emulation-failure exits depending on where translation or host memory access failed.
- `vmx_write_encls_bitmap()` programs `ENCLS_EXITING_BITMAP` so hardware intercepts only the leaves KVM must emulate or leaves L1 requested in nested mode.

## Dependencies
- SGX architecture helpers from `<asm/sgx.h>` and `<asm/msr.h>`.
- VMX state helpers from `vmx.h`, nested VMX helpers from `nested.h`, and cache register helpers from `kvm_cache_regs.h`.
- Guest memory translation and exception injection from generic KVM MMU/x86 code.

## Integration Points
- Connected to the VMX exit handler path through `handle_encls()`.
- Shares VMCS programming with nested VMX via `vmx_write_encls_bitmap(struct vmcs12 *vmcs12)`.
- Uses guest CPUID exposure and KVM memory slots to decide whether to emulate or fail ENCLS operations.

## Risks
- The file is security-sensitive: `ECREATE` explicitly deep-copies contents to avoid TOCTOU against host userspace memory.
- SGX fault classification is heuristic in places because EPCM-specific page-fault detail is not fully plumbed through helper APIs.
- Launch-control behavior depends on host SGX-LC availability and current MSR state, so capability mismatches can be subtle.

## Test/Build Signals
- Build signals include `CONFIG_X86_SGX_KVM`, SGX VMX capability checks, and nested ENCLS interception support.
- Runtime warnings occur on impossible ENCLS exits and CPUID/provisioning mismatches.
- Real validation relies on SGX-enabled KVM selftests or guest enclave creation flows; there are no file-local tests.
