# Research: sources/linux/arch/powerpc/kvm/booke_emulate.c

## Purpose
This file implements the generic BookE instruction and SPR emulation layer used when guest execution traps on privileged operations that KVM handles in software. It covers return-from-interrupt instructions, MSR manipulation, and a broad set of BookE SPR read/write paths, including debug resources and interrupt-vector registers.

## Important APIs/data structures
- `kvmppc_booke_emulate_op()` is the main opcode dispatcher for BookE-specific instruction emulation.
- Internal helpers `kvmppc_emul_rfi()`, `kvmppc_emul_rfci()`, and `kvmppc_emul_rfdi()` restore guest PC/MSR from saved SRR/CSRR/DSRR state.
- `kvmppc_booke_emulate_mtspr()` and `kvmppc_booke_emulate_mfspr()` implement guest-visible SPR writes and reads.
- The code operates on `struct kvm_vcpu` fields such as `arch.shared`, `arch.csrr*`, `arch.dsrr*`, `arch.dbg_reg`, `arch.dbsr`, `arch.ivor[]`, `arch.tcr/tsr`, `arch.ivpr`, and optional `arch.epcr`.
- Debug register writes are sanitized, for example `DBCR0` is masked down to allowed guest-controlled bits.

## Control flow
- `kvmppc_booke_emulate_op()` decodes the trapped instruction by primary opcode and XOP.
- For `rfi`/`rfci`/`rfdi`, it restores guest control flow and suppresses PC advance.
- For `mfmsr`, `mtmsr`, `wrtee`, and `wrteei`, it directly updates guest register state and records an emulated-exit subtype.
- If the trap was an SPR write, `kvmppc_booke_emulate_mtspr()` updates the matching software backing store, defers to timer/MSR helper functions where necessary, and synchronizes hardware debug registers when guest-owned debug state changed.
- If the trap was an SPR read, `kvmppc_booke_emulate_mfspr()` returns the software-backed value or fails so a higher layer can continue handling or report an unsupported access.

## Dependencies
- Includes `asm/disassemble.h` for instruction field decoders like `get_op()`, `get_xop()`, `get_rs()`, and `get_rt()`.
- Relies on helper APIs declared in `booke.h`, especially `kvmppc_set_msr()`, `kvmppc_set_tcr()`, `kvmppc_clr_tsr_bits()`, and debug dequeue helpers.
- Depends on broad `struct kvm_vcpu` state defined in PowerPC KVM core headers.
- Behavior varies with config symbols such as `CONFIG_PPC_ADV_DEBUG_IACS`, `CONFIG_KVM_BOOKE_HV`, and `CONFIG_64BIT`.

## Integration points
- Called from generic emulation flow in `booke.c` through `kvmppc_emulate_instruction()` and the BookE/e500 emulate hooks.
- Shares debug ownership semantics with `kvm_arch_vcpu_ioctl_set_guest_debug()` in `booke.c`.
- e500-specific emulation extends this file rather than replacing it; `e500_emulate.c` falls back to these handlers when an opcode or SPR is generic BookE.

## Risks
- SPR emulation is partly configuration-sensitive; invoking the wrong path in HV vs PR mode can return incorrect values for registers that are live in hardware rather than software-backed.
- Guest debug ownership rules are delicate: accesses are silently suppressed when userspace debugging owns the resource, which is correct for isolation but easy to misread as a successful guest write.
- Timer and interrupt-vector SPR writes have immediate behavioral consequences; inconsistent state between the emulated backing store and the actual run loop would cause hard-to-debug guest exception routing bugs.

## Test/build signals
- Build coverage depends on compile-time branches for debug-register count, 64-bit EPCR support, and HV mode.
- Runtime signals are successful emulation of MSR-changing instructions, correct return-from-exception behavior, and correct guest-visible SPR reads/writes during trapped execution.
- Debugger-oriented flows are a strong signal surface: guest breakpoints, watchpoints, and DBSR clearing/dequeue behavior should match userspace expectations.
