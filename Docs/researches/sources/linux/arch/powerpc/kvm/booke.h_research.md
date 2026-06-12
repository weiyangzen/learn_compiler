# Research: sources/linux/arch/powerpc/kvm/booke.h

## Purpose
This header defines the BookE KVM sub-architecture contract used by the C and assembly implementation in the same directory. It centralizes interrupt-priority numbering, bitmasks for pending-interrupt classes, and the prototypes that bind generic KVM PowerPC code to BookE-specific state management, emulation, and low-level guest entry/exit helpers.

## Important APIs/data structures
- `BOOKE_IRQPRIO_*` constants define the logical interrupt priority order used by the runtime delivery code and by IVOR array indexing.
- `BOOKE_IRQMASK_EE` and `BOOKE_IRQMASK_CE` group priorities gated by `MSR_EE` and `MSR_CE`.
- `enum int_class` classifies interrupt delivery paths into non-critical, critical, machine-check, and debug classes.
- Exported globals `kvmppc_booke_handlers` and `kvmppc_booke_handler_addr[]` connect C setup code with assembly exception stubs.
- Function declarations expose the key BookE hooks: `kvmppc_set_msr()`, timer register setters, instruction/SPR emulation entry points, SPE save/restore helpers, vCPU load/put hooks, and `kvmppc_handle_exit()`.
- The header also declares e500-specific emulator extension hooks (`kvmppc_core_emulate_*_e500`) so `booke_emulate.c` and e500 code can layer additional semantics onto generic BookE emulation.

## Control flow
This file does not execute logic directly, but it defines the control-flow vocabulary used elsewhere:
- Exception vectors are normalized into `BOOKE_IRQPRIO_*` indices.
- Assembly entry code reports exits using those vector numbers.
- `booke.c` consumes the same priority indices to queue and deliver pending exceptions.
- `booke_emulate.c` and `e500_emulate.c` implement the declared emulation hooks for instructions and SPR accesses.

## Dependencies
- Includes `linux/kvm_host.h` and `asm/kvm_ppc.h` for `struct kvm_vcpu` and PowerPC KVM interfaces.
- Includes `asm/switch_to.h` and local `timing.h`, reflecting its role in low-level context switching and timing-aware entry/exit accounting.
- Compile-time shape depends on configuration symbols such as `CONFIG_SPE_POSSIBLE`, `CONFIG_PPC_E500MC`, and `CONFIG_KVM_BOOKE_HV`, which alter valid priority definitions and available helpers.

## Integration points
- Used by `booke.c` for interrupt delivery, vCPU lifecycle, register ioctls, and exit dispatch.
- Used by `booke_emulate.c` to share MSR and SPR emulation APIs.
- Used by `booke_interrupts.S` and `bookehv_interrupts.S` indirectly through matching interrupt numbering and handler symbol declarations.
- Used by e500-specific files to extend BookE behavior without redefining the base interfaces.

## Risks
- The priority constants are ABI-like internal contracts; changing numbering would silently break IVOR indexing, assembly vector tables, and interrupt delivery order.
- Conditional definitions reuse numeric slots depending on configuration (`SPE` vs `ALTIVEC`), so cross-file reasoning must follow the active build configuration.
- Duplicate declarations for e500 emulate helpers appear in the header; harmless, but they increase maintenance noise and make accidental divergence easier.

## Test/build signals
- Successful compilation requires this header to stay consistent with assembly vector tables and the switch statements in `booke.c` and `booke_emulate.c`.
- Build-time configuration combinations (`BOOKE_HV`, `SPE`, `ALTIVEC`, `E500MC`) are the main signal surface, because they change which priorities and APIs are valid.
- No direct runtime tests live here; correctness is inferred from guest entry/exit, exception delivery, and instruction emulation working across the dependent files.
