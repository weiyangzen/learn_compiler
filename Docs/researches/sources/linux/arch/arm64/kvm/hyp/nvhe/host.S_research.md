# Research: sources/linux/arch/arm64/kvm/hyp/nvhe/host.S

## Purpose
This assembly file is the host-side trap and return path for nVHE EL2. It saves host context on entry to EL2, calls the C trap dispatcher, restores context on return, provides panic exit plumbing, and defines the EL2 host vector table.

## Important APIs/data structures
- `__host_exit` saves the host register file into `struct kvm_cpu_context`, handles pointer-auth key switching, and calls `handle_trap`.
- `__host_enter` and the internal restore labels perform the inverse register restore and `eret`.
- `__hyp_do_panic` prepares a return into the host panic handler with ESR/FAR/HPFAR context and optional stage-2 disable.
- `__host_hvc` distinguishes protected-mode exits from stub HVC calls.
- `__kvm_hyp_host_vector` is the EL2 vector table used while running host code at EL1.
- `__kvm_hyp_host_forward_smc` performs a raw SMC using register contents stored in a host context structure.

## Control flow
- A synchronous host exception reaches `__kvm_hyp_host_vector`; HVC traps branch into `__host_hvc`, everything else falls through `__host_exit`.
- `__host_exit` saves the live EL1 register state, optionally swaps pointer-auth keys between host and hyp, and branches into `handle_trap`.
- The C dispatcher eventually returns to `__host_enter_restore_full`, which restores keys and general-purpose registers before `eret`.
- Panic flow is separate: `hyp_panic` code enters `__hyp_do_panic`, which programs `SPSR_EL2`/`ELR_EL2` for the host panic handler and returns directly to EL1 with panic arguments.

## Dependencies
- Relies on many KVM assembly helpers from `asm/kvm_asm.h`, `asm/assembler.h`, and ptrauth macros from `asm/kvm_ptrauth.h`.
- Calls into the C trap layer through `handle_trap` and the host panic symbol `nvhe_hyp_panic_handler`.
- Uses alternative patching for pointer authentication and protected mode behavior.

## Integration points
- `hyp-init.S` installs `__kvm_hyp_host_vector` into `VBAR_EL2`.
- `hyp-main.c` assumes `__host_exit` passes a fully populated host context and that forwarded SMCs preserve x0-x17 in the same layout.
- Stub HVC handling links this file with `__kvm_handle_stub_hvc` from `hyp-init.S`.

## Risks
- The code is extremely ordering-sensitive: saving/restoring keys, registers, and stack state in the wrong sequence would corrupt the host context.
- Invalid EL2 vector entries deliberately panic, and comments note that exceptions taken mid-save or mid-restore may produce incomplete diagnostics.
- Stack overflow detection depends on the `NVHE_STACK_SHIFT` guard-bit invariant established by stack allocation logic in `mm.c`.

## Test/build signals
- The vector macro emits `.error` if a synchronous vector exceeds the architectural 0x80-byte slot.
- Alternative patch sites for protected mode and pointer authentication show this file is built across multiple capability profiles.
- Comments around SMCCC register preservation and panic handling act as ABI-level correctness checks for callers in C.
