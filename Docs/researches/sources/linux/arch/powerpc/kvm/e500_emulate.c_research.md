# Research: sources/linux/arch/powerpc/kvm/e500_emulate.c

## Purpose
This file extends generic BookE instruction and SPR emulation with e500-specific behavior. It handles TLB-management instructions, e500 implementation SPRs, doorbell messaging on supporting cores, hypervisor-private emulation cases, and MAS/PID register exposure.

## Important APIs/data structures
- `kvmppc_core_emulate_op_e500()` is the top-level e500 opcode dispatcher.
- Helpers include `dbell2prio()`, `kvmppc_e500_emul_msgclr()`, `kvmppc_e500_emul_msgsnd()`, `kvmppc_e500_emul_ehpriv()`, `kvmppc_e500_emul_dcbtls()`, and `kvmppc_e500_emul_mftmr()`.
- `kvmppc_core_emulate_mtspr_e500()` and `kvmppc_core_emulate_mfspr_e500()` implement e500-specific SPR write/read semantics.
- It operates on `struct kvmppc_vcpu_e500` via `to_e500(vcpu)` for cache CSR, HID, SVR, PID, and MAS state.
- TLB-management hooks are delegated to external e500 MMU helpers such as `kvmppc_e500_emul_tlbre()`, `kvmppc_e500_emul_tlbwe()`, `kvmppc_e500_emul_tlbsx()`, `kvmppc_e500_emul_tlbilx()`, and `kvmppc_e500_emul_tlbivax()`.

## Control flow
- Trapped opcode execution enters `kvmppc_core_emulate_op_e500()`, which decodes opcode 31/XOP variants.
- e500-only operations are handled first: cache-lock emulation (`dcbtls`), inter-vCPU doorbells (`msgsnd`/`msgclr`), TLB reads/writes/search/invalidate operations, thread-management reads (`mftmr`), and `ehpriv` exits.
- Unrecognized operations fall back to `kvmppc_booke_emulate_op()`, preserving generic BookE support.
- SPR write traps flow through `kvmppc_core_emulate_mtspr_e500()`, which updates MAS/PID state, implementation registers, extra IVORs, and MMU control state, or delegates to generic BookE SPR emulation.
- SPR read traps follow the same pattern through `kvmppc_core_emulate_mfspr_e500()`.

## Dependencies
- Includes instruction decoders from `asm/disassemble.h`, doorbell bit definitions from `asm/dbell.h`, and BookE register definitions from `asm/reg_booke.h`.
- Depends on `booke.h` for generic fallback emulation and interrupt priorities.
- Depends on `e500.h` for `struct kvmppc_vcpu_e500`, feature flags, and TLB helper declarations.
- Compile-time branches rely on `CONFIG_KVM_E500MC`, `CONFIG_KVM_BOOKE_HV`, `CONFIG_SPE_POSSIBLE`, and `CONFIG_ALTIVEC`.

## Integration points
- Wired into the e500 KVM ops table in `e500.c` as the architecture-specific emulate hooks.
- Cooperates with `booke.c` exit handling, which routes trapped instructions into the emulator stack.
- Works with the e500 MMU/TLB implementation by dispatching TLB instructions into helper functions defined elsewhere in the e500 code.
- Doorbell emulation integrates with the common pending-exception bitmap and `kvm_vcpu_kick()` wakeup path.

## Risks
- `kvmppc_e500_emul_msgsnd()` derives `prio` from `rb` instead of the loaded `param`, which is notable because neighboring code suggests the message type should come from the guest value; if intentional, it is non-obvious and worth scrutiny.
- MAS/PID emulation must remain synchronized with the real MMU/TLB code; stale or partially updated MAS backing state would break later TLB instructions.
- Some SPR behavior intentionally bends architectural purity for compatibility, such as exposing `EPTCFG` even when the feature is disabled for legacy Linux guests. That helps guests boot but can mask misconfiguration.

## Test/build signals
- Build signals come from configuration-specific paths for E500MC doorbells, HV mode, SPE, and AltiVec.
- Runtime validation centers on guest TLB instruction behavior, correct MAS/PID register visibility, and correct doorbell interrupt injection/clearing.
- Hypervisor-private exit handling through `ehpriv` is another observable path because it should produce explicit userspace debug exits.
