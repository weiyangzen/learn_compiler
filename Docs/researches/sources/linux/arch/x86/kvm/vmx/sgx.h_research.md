# Research: sources/linux/arch/x86/kvm/vmx/sgx.h

## Purpose
Declares VMX SGX virtualization entry points and provides the disabled-feature fallback when `CONFIG_X86_SGX_KVM` is off.

## Important APIs/Data Structures
- `enable_sgx`: module parameter-backed feature toggle.
- `handle_encls()`: ENCLS exit handler.
- `setup_default_sgx_lepubkeyhash()`, `vcpu_setup_sgx_lepubkeyhash()`: launch hash initialization hooks.
- `vmx_write_encls_bitmap()`: VMCS ENCLS interception programming hook.

## Control Flow
- Under `CONFIG_X86_SGX_KVM`, callers use real implementations from `sgx.c`.
- Without SGX KVM support, the inline fallback only forces `ENCLS_EXITING_BITMAP` to all ones when hardware supports ENCLS VM-exit, ensuring all ENCLS leaves trap instead of executing.

## Dependencies
- `linux/kvm_host.h`, VMX capability checks from `capabilities.h`, and VMCS write helpers from `vmx_ops.h`.

## Integration Points
- Included by VMX core and nested VMX setup code that needs to configure ENCLS interception.
- The fallback behavior preserves a consistent guest ABI even when SGX virtualization support is compiled out.

## Risks
- The compile-time dual implementation means callers must not assume SGX functionality exists just because the symbols compile.
- The fallback path depends on VMX hardware ENCLS interception support for correct trap-all behavior.

## Test/Build Signals
- Build-time signal is whether `CONFIG_X86_SGX_KVM` selects real implementations or inline stubs.
- Runtime behavior is easy to spot: with SGX disabled, ENCLS should always trap and be handled elsewhere as unsupported.
