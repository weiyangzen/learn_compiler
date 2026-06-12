# Research: sources/linux/arch/arm64/kvm/hyp/include/hyp/adjust_pc.h

## Purpose
This header provides inline helpers for advancing guest or host PC after an instruction was emulated in hyp, including the special case where guest sysregs are still live in hardware.

## Important APIs/Data Structures
- Exposes `kvm_skip_instr()`, `__kvm_skip_instr()`, and `kvm_skip_host_instr()`.
- Uses vCPU accessors such as `vcpu_pc()`, `vcpu_cpsr()`, and live EL2 `ELR/SPSR` sysregs.

## Control Flow
- `kvm_skip_instr()` selects AArch32 or AArch64 PC advancement, clears `BTYPE` for AArch64, and advances the single-step state machine by clearing `DBG_SPSR_SS`.
- `__kvm_skip_instr()` snapshots live `ELR/SPSR` into the vCPU context, calls `kvm_skip_instr()`, then writes the updated values back to hardware.
- `kvm_skip_host_instr()` simply advances host `ELR_EL2` by 4 bytes, assuming a 64-bit host.

## Dependencies
- Depends on `asm/kvm_emulate.h` and `asm/kvm_host.h` register accessors.
- AArch32 advancement relies on `kvm_skip_instr32()` from `hyp/aarch32.c`.

## Integration Points
- Used by hyp sysreg/timer handlers in `hyp/include/hyp/switch.h`.
- Used by nested and exception logic when emulation happens before a full guest context save.

## Risks
- Incorrect PC advancement or failure to clear single-step state will cause repeated traps or wrong debug behavior.
- `__kvm_skip_instr()` is only safe while the guest EL1/EL2 return state is still live in hardware.

## Test/Build Signals
- No direct runtime assertions exist here.
- Correctness is indirectly tested by successful completion of emulated sysreg, timer, and trap instructions.
