# Research: sources/linux/arch/powerpc/kvm/emulate.c

## Purpose
Provides generic instruction emulation for trapped PowerPC operations that KVM handles in software, especially SPR access, decrementer emulation, trap instructions, and fallback dispatch into subarchitecture-specific emulation.

## Important APIs/Data Structures
Core entry points are `kvmppc_emulate_dec()`, `kvmppc_get_dec()`, and `kvmppc_emulate_instruction()`. Internal helpers `kvmppc_emulate_mtspr()` and `kvmppc_emulate_mfspr()` cover common SPR cases before delegating to `vcpu->kvm->arch.kvm_ops->emulate_mtspr/mfspr`. The file updates `vcpu->arch.dec`, `dec_timer`, `dec_jiffies`, GPRs, SRR state, and exit-type statistics.

## Control Flow
`kvmppc_emulate_instruction()` fetches the trapped instruction with `kvmppc_get_last_inst()`, decodes opcode/XOP fields, handles generic cases locally, and falls back to the subarch `emulate_op()` hook if the instruction is not one of the built-ins. Trap-class instructions queue program exceptions without advancing the PC. Successful emulation emits `trace_kvm_ppc_instr()` and advances the PC by 4, while `EMULATE_AGAIN` suppresses advancement and lets the guest retry after state changes. Decrementer writes re-arm an hrtimer using host timebase conversions.

## Dependencies
Depends on generic KVM host types, PowerPC opcode/decoder helpers, `timing.h` for exit classification, and `trace.h` for instruction tracing. It also uses subarch hooks exposed through `kvm_ops`.

## Integration Points
Called from higher-level exit handling when the guest traps on privileged or unimplemented instructions. Its subarch fallback is what lets e500, Book3S PR, or HV implementations extend the common decoder without duplicating the shared cases handled here.

## Risks
Instruction emulation is sensitive to PC advancement rules and exception fidelity; a wrong `advance` decision can create infinite loops or skipped instructions. The decoder explicitly assumes 4-byte instruction length in the final PC update comment, so prefixed-instruction support would require changes. Timebase/decrementer emulation also depends on host and guest tick assumptions staying aligned.

## Test/Build Signals
The file exports `kvmppc_emulate_instruction()`, which is a direct integration signal. Tracing via `trace_kvm_ppc_instr()` and exit typing through `timing.h` provide runtime observability. Useful tests are MFSPR/MTSPR behavior, DEC reads/writes, software breakpoints, and unsupported-op fallback into subarch handlers.
