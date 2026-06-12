# Research: sources/linux/arch/alpha/kernel/traps.c

## Purpose
Implements Alpha trap and exception handling for instruction faults, arithmetic faults, debug traps, kernel/user unaligned accesses, register dumping, and PAL trap-vector installation.

## Important APIs/Data Structures
- Diagnostics: `dik_show_regs`, `dik_show_code`, `dik_show_trace`, `show_stack`, `die_if_kernel`.
- Floating-point emulation hooks: `alpha_fp_emul_imprecise`, `alpha_fp_emul`.
- Trap handlers: `do_entArith`, `do_entIF`, `do_entDbg`, `do_entUna`, `do_entUnaUser`.
- Unaligned-access support types: `struct allregs`, `struct unaligned_stat`, `unaligned[]`, `unauser_reg_offsets`.
- Helpers: `s_mem_to_reg`, `s_reg_to_mem`, `trap_init`.

## Control Flow
PAL trap entry points eventually land in the `do_ent*` handlers. `do_entIF` distinguishes breakpoint, bugcheck, gentrap, FEN fault, illegal opcode, and WTINT emulation cases, then signals user tasks or kills the kernel path. `do_entUna` handles kernel unaligned loads/stores with hand-written instruction sequences and `search_exception_tables` forwarding when possible. `do_entUnaUser` checks UAC policy bits, attempts slow software emulation for integer and some FP memory operations, and synthesizes `SIGSEGV` or `SIGBUS` on failure. `trap_init` finishes by publishing the trap entry addresses to PAL via `wrent`.

## Dependencies
- Generic Linux signal, extable, ratelimit, kallsyms, CPU, MM, and uaccess support.
- Alpha-specific PAL/sysinfo/HWRPB/MMU helpers, FP register accessors, and trap entry symbols such as `entArith`, `entMM`, `entIF`, `entUna`, `entSys`, and `entDbg`.
- Optional math emulation implementation loaded through exported function pointers.

## Integration Points
- Exported GPL symbols `alpha_fp_emul_imprecise` and `alpha_fp_emul` let separate math-emulation code plug into arithmetic traps.
- The exception-table search path ties unaligned kernel traps into generic fault-fixup infrastructure.
- `trap_init` is an arch boot-stage initializer that makes PAL deliver later faults into this file.

## Risks
- This is high-stakes arch code: mistakes can corrupt signal delivery, panic paths, or silently emulate the wrong memory operation.
- The user unaligned-access emulator handles many instruction variants manually and intentionally does not support some classes; behavior depends on UAC thread flags and precise instruction decoding.
- The code mixes debug printing, fatal paths, signal construction, and PAL-level setup, so refactors can break unrelated trap classes.

## Test/Build Signals
- Build success requires all Alpha trap entry symbols and optional FP emulation linkage.
- Runtime validation includes correct signal delivery for illegal instructions and unaligned accesses, useful kernel oops diagnostics, and successful boot after `trap_init`.
