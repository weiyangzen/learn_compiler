# Research: sources/linux/arch/mips/loongson64/cop2-ex.c

## Purpose
- Handles Loongson COP2 exception notifications, especially unaligned and extended load/store operations tied to Loongson-3 instructions.

## Important APIs/Data Structures
- `loongson_cu2_call()` is a notifier callback that handles `CU2_EXCEPTION`, `CU2_LWC2_OP`, `CU2_SWC2_OP`, `CU2_LDC2_OP`, and `CU2_SDC2_OP` actions.
- The code manipulates `pt_regs`, user memory through `Load*`/`Store*` helpers, and current-thread FPU state when COP2 encodes FPR accesses.

## Control Flow
- On a CU2 unusable exception it enables CU1/CU2 and restores FPU ownership if needed; on load/store actions it validates user access, emulates the requested transfer width or FPR/GPR target, advances EPC, or falls back to fixup, `SIGSEGV`, or `SIGBUS`.

## Dependencies
- Depends on the MIPS COP2 notifier framework, branch/EPC helpers, and low-level unaligned access helpers.

## Integration Points
- Registered with `cu2_notifier()` at early init so Loongson-specific COP2 sequences can execute even when generic MIPS would fault.

## Risks
- This code touches user memory, EPC rollback, and lazy FPU state, so subtle mistakes become hard-to-debug data corruption or signal-delivery bugs.

## Test/Build Signals
- Runtime validation requires exercising Loongson COP2 load/store instructions, especially unaligned cases and mixed GPR/FPR paths.
