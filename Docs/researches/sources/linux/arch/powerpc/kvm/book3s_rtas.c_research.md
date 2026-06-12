# Research: sources/linux/arch/powerpc/kvm/book3s_rtas.c

## Purpose
This file implements RTAS token registration and RTAS hypercall dispatch for Book3S KVM guests. It allows userspace to define guest-visible RTAS tokens, maps those tokens to a small set of in-kernel handlers, and executes those handlers when the guest issues `H_RTAS`.

## Important APIs/Data Structures
- Token management:
  - `kvm_vm_ioctl_rtas_define_token()`
  - `rtas_token_define()`
  - `rtas_token_undefine()`
  - `kvmppc_rtas_tokens_free()`
- Hypercall entry point:
  - `int kvmppc_rtas_hcall(struct kvm_vcpu *vcpu)`
- RTAS handler table:
  - `struct rtas_handler`
  - `struct rtas_token_definition`
  - `rtas_handlers[]`
- Built-in handlers under `CONFIG_KVM_XICS`:
  - `kvm_rtas_set_xive()`
  - `kvm_rtas_get_xive()`
  - `kvm_rtas_int_off()`
  - `kvm_rtas_int_on()`

## Control Flow
- Userspace setup:
  - `kvm_vm_ioctl_rtas_define_token()` copies `struct kvm_rtas_token_args` from userspace and, under `kvm->arch.rtas_token_lock`, either defines or undefines a token.
  - `rtas_token_define()` rejects duplicate numeric tokens, finds a supported handler name, allocates a token-definition object, and appends it to the per-VM list.
- Guest hypercall dispatch:
  - `kvmppc_rtas_hcall()` reads the guest RTAS argument block from guest physical memory using `r4 & KVM_PAM`.
  - It validates `nargs` enough to avoid overflowing the inline `args[]` array and rewrites `args.rets` to point into the local copy.
  - Under the RTAS token mutex, it scans the installed token list for a matching numeric token and invokes the corresponding handler.
  - On success it restores the original guest `rets` pointer value in the copied struct and writes the full argument block back to guest memory.
- XICS/XIVE-specific handlers simply validate argument counts, decode big-endian arguments, call either XIVE or XICS helpers, and write RTAS-style return codes.

## Dependencies
- Depends on generic KVM guest-memory helpers `kvm_read_guest()` and `kvm_write_guest()`.
- Uses PowerPC RTAS argument layout from `<asm/rtas.h>`.
- Built-in interrupt-related RTAS services delegate to either XICS or XIVE backends depending on `xics_on_xive()`.
- Synchronization uses `kvm->arch.rtas_token_lock`.

## Integration Points
- `H_RTAS` from PAPR guests reaches this file through `book3s_pr_papr.c`.
- Userspace controls which RTAS names are exposed by issuing the RTAS-define ioctl.
- The handler set is intentionally narrow and currently focused on interrupt-controller operations rather than general RTAS emulation.

## Risks
- If guest memory for the RTAS argument block is invalid or `nargs` is malformed, the code returns an error to host userspace instead of synthesizing a guest RTAS failure; the comment explicitly says userspace should kill the guest in that case.
- Handler lookup is linear in the number of installed RTAS tokens.
- The built-in handler set is small, so firmware/kernel expectations beyond the defined tokens must be satisfied elsewhere or fail cleanly.
- The implementation depends on careful repair of the `rets` pointer inside the copied RTAS argument block; mistakes there would corrupt guest memory layout.

## Test/Build Signals
- Build behavior changes under `CONFIG_KVM_XICS`; without it, the handler table is effectively empty.
- Correct runtime behavior includes successful token define/undefine ioctls, correct big-endian RTAS argument parsing, and successful guest `H_RTAS` round-trips through guest memory.
- Cleanup correctness is signaled by `kvmppc_rtas_tokens_free()` emptying the per-VM token list on teardown.
