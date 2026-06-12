# Research: sources/linux/arch/powerpc/kernel/align.c

## Purpose
Implements PowerPC alignment-fault handling and limited software emulation for misaligned loads, stores, cache block zeroing, and selected SPE operations when the hardware traps instead of completing the access.

## Important APIs/Data Structures
- Key macros: INVALID, LD, ST, SE, SW, E4, E8, EVLDD
- Declared types: struct aligninfo, struct instruction_op
- Exported declarations: flush_spe_to_thread(current);; unsafe_get_user(temp.v[0], p++, efault);; unsafe_get_user(temp.v[1], p++, efault);; unsafe_get_user(temp.v[2], p++, efault);; unsafe_get_user(temp.v[3], p++, efault);; unsafe_get_user(temp.v[4], p++, efault);; unsafe_get_user(temp.v[5], p++, efault);; unsafe_get_user(temp.v[6], p++, efault);
- Main functions: fix_alignment

## Control Flow
The top-level path is `fix_alignment()`. It fetches the faulting instruction from kernel or user memory, normalizes endianness, special-cases SPE opcodes and ISA 3.0 copy/paste instructions, then calls `analyse_instr()` to classify the operation. Cache block zero faults are redirected to `emulate_dcbz()`, supported load/store faults go through `emulate_loadstore()`, and unsupported atomic or synchronization-sensitive forms return errors that lead to `SIGBUS` or other fault handling. Under `CONFIG_SPE`, `emulate_spe()` reconstructs register or memory payloads byte by byte with guarded user accesses and writes results back into SPE state or user memory.

## Dependencies
- Includes: #include <linux/kernel.h>, #include <linux/mm.h>, #include <asm/processor.h>, #include <linux/uaccess.h>, #include <asm/cache.h>, #include <asm/cputable.h>, #include <asm/emulated_ops.h>, #include <asm/switch_to.h>, #include <asm/disassemble.h>, #include <asm/cpu_has_feature.h>
- Notable compile-time symbols: INVALID, LD, ST, SE, SW, E4, E8, EVLDD, EVLDW, EVLDH

## Integration Points
Depends on instruction decode helpers from `asm/disassemble.h` and `asm/inst.h`, feature probes from `asm/cpu_has_feature.h`, user access helpers, per-thread SPE state in `current->thread`, and warning hooks such as `PPC_WARN_ALIGNMENT()`. It sits on the exception path, so callers are the architecture trap handlers rather than ordinary C code.

## Risks
Any decode bug or endian mistake can silently corrupt user data on fault recovery. Because the code touches user memory, register state, and optional SPE state while handling an exception, it is sensitive to reentrancy assumptions, privilege checks, and feature gating.

## Test/Build Signals
Build coverage comes from successful compilation with and without `CONFIG_SPE`. Runtime signals include alignment exception selftests, ptrace or signal-frame validation after forced unaligned accesses, and platform testing on both big-endian and the remaining little-endian-capable hardware paths.
