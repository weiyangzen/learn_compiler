# Research: sources/linux/arch/m68k/include/asm/atomic.h

## Purpose
This header implements the m68k architecture-specific atomic integer operations used by the generic kernel atomic API.

## Important APIs/Data Structures
The public surface is the `arch_atomic_*` family: `read`, `set`, `add`, `sub`, `add_return`, `sub_return`, `fetch_add`, `fetch_sub`, `fetch_and`, `fetch_or`, `fetch_xor`, `inc`, `dec`, `dec_and_test`, `inc_and_test`, `cmpxchg`, `xchg`, `sub_and_test`, and `add_negative`. The implementation uses the `atomic_t` structure from generic kernel code, `local_irq_save/restore`, and optionally CAS-based read-modify-write sequences when `CONFIG_RMW_INSNS` is available.

## Control Flow
Two main control-flow paths exist. On CPUs with RMW instructions, `ATOMIC_OP_RETURN` and `ATOMIC_FETCH_OP` loop with `casl` until the memory value matches the expected prior value. Without RMW instructions, the code falls back to IRQ-masked critical sections that read and update `v->counter` directly.

## Dependencies
The header depends on `linux/types.h`, `linux/irqflags.h`, `asm/cmpxchg.h`, and `asm/barrier.h`. It also depends on `CONFIG_COLDFIRE` and `CONFIG_RMW_INSNS` to select legal asm constraints and implementation strategy.

## Integration Points
It plugs into the generic Linux atomic API and is used throughout the kernel for reference counts, flags, and counters on m68k builds.

## Risks
The file explicitly assumes no SMP m68k systems, so its IRQ-masking fallback is only safe under that model. Any future concurrency model change would require revisiting the implementation. The split between ColdFire and classic m68k asm constraints also makes portability sensitive to CPU configuration.

## Test/Build Signals
Build signals are successful compilation of generic atomic users against the m68k backend. Runtime confidence comes from atomic API tests and the absence of counter corruption in heavy interrupt-driven code paths.
