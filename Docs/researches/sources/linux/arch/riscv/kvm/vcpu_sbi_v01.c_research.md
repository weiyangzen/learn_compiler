# Research: sources/linux/arch/riscv/kvm/vcpu_sbi_v01.c

## Purpose
Implements legacy SBI v0.1 calls for older guests, covering timer, IPI, remote fences, console forwarding, and shutdown.

## Important APIs/data structures
- `kvm_sbi_ext_v01_handler()`: legacy extension dispatcher keyed by `a7`.
- `vcpu_sbi_ext_v01`: descriptor covering the contiguous SBI v0.1 ID range.

## Control flow
- Console getchar/putchar always forward to userspace.
- Timer programming uses `kvm_riscv_vcpu_timer_next_event()`.
- `CLEAR_IPI` and `SEND_IPI` manipulate `IRQ_VS_SOFT`, reading the hart mask from guest memory when necessary.
- Remote fence operations map to the same KVM fence helpers used by modern RFENCE, using current VMID for address-space-specific variants.
- `SHUTDOWN` becomes a system shutdown event and exits to userspace.

## Dependencies
- Guest unprivileged memory read helper `kvm_riscv_vcpu_unpriv_read()` for hart mask fetches.
- Timer, interrupt, fence, and system reset helpers from neighboring KVM files.

## Integration points
- Only present when `CONFIG_RISCV_SBI_V01` is enabled and when the SBI registry enables the descriptor.
- Serves compatibility guests that do not use the modern TIME/IPI/RFENCE/SRST split.

## Risks
- Mask reads from guest memory can trap; trap redirection is handled through `retdata->utrap`.
- Legacy ABI maintenance adds an extra return-convention path in the central SBI dispatcher.

## Test/build signals
- Build gating is explicit through `CONFIG_RISCV_SBI_V01`.
- Runtime signal is successful boot of legacy SBI guests and expected userspace exits for console/shutdown operations.
