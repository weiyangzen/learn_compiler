# Research: sources/linux/arch/powerpc/include/asm/probes.h

## Purpose
Defines common probe and single-step helpers for PowerPC instruction instrumentation, especially around breakpoint insertion and safe single-step emulation.

## Important APIs/data structures
The header exports `BREAKPOINT_INSTRUCTION`, trap-recognition macros (`IS_TW`, `IS_TD`, `IS_TWI`, `IS_TDI`, `is_trap()`), `MSR_SINGLESTEP`, and two key inline helpers: `can_single_step()` and `enable_single_step()`. These rely on opcode constants from `ppc-opcode.h` and register manipulation helpers from `ptrace.h` and `reg.h`.

## Control flow
Instrumentation code first classifies an instruction and asks `can_single_step()` whether execution should advance through hardware single-step rather than special-case handling. If allowed, `enable_single_step()` updates the return MSR in `pt_regs`; on advanced-debug BookE systems it also disables CE temporarily and arms DBCR0 so the probe trap is delivered for the intended instruction.

## Dependencies
The header depends on Linux types, PowerPC disassembly helpers, opcode definitions, `pt_regs`, MSR bits, and debug SPR accessors such as `mtspr()`/`mfspr()`. Behavior changes between PPC64 and PPC32 and between advanced-debug and standard debug-register configurations.

## Integration points
It is shared support for kprobes and other probe-like instrumentation that must classify trap instructions and single-step safely. The inline helpers bridge instruction decoding with low-level exception-return state manipulation.

## Risks
Single-step safety is architecture-specific, and the rejected opcode list must stay aligned with actual trap, return-from-interrupt, and low-power instructions. If the filter is incomplete or the debug-register programming is wrong, probes can single-step the wrong instruction or take an unexpected exception type.

## Test/build signals
Build validation comes from PowerPC probe-enabled kernels across Book3S and BookE configurations. Runtime validation requires successful breakpoint insertion, correct stepping through ordinary instructions, and safe handling of the disallowed instruction classes listed in `can_single_step()`.
