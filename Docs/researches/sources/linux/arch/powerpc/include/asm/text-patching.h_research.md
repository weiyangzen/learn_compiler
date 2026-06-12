# Research: sources/linux/arch/powerpc/include/asm/text-patching.h

## Purpose
Instruction-patching helpers for modifying live PowerPC text, branches, TOC loads, and alternative sequences. The header comment frames it as Flags for create_branch: "b"   == create_branch(addr, target, 0); "ba"  == create_branch(addr, target, BRANCH_ABSOLUTE);.

## Important APIs/Data Structures
Key callable entry points include `is_offset_in_branch_range`, `is_offset_in_cond_branch_range`, `create_branch`, `create_cond_branch`, `patch_branch`, `patch_instruction`, `raw_patch_instruction`, `patch_instructions`. Important compile-time constants/macros include `_ASM_POWERPC_CODE_PATCHING_H`, `BRANCH_SET_LINK`, `BRANCH_ABSOLUTE`, `patch_u64`, `patch_u32`, `OP_RT_RA_MASK`, `LIS_R2`, `ADDIS_R2_R12`. Its direct include surface ties it to `asm/types.h`, `asm/ppc-opcode.h`, `linux/string.h`, `linux/kallsyms.h`, `asm/asm-compat.h`, `asm/inst.h`.

## Control Flow
There is little standalone runtime logic in the header itself, but it shapes hot patching, tracing, and diagnostic flow. Core code reaches the macros or helpers here exactly at the points where it emits trampolines, logs entry/exit events, patches instructions, or seeds stack-protection state.

## Dependencies
Direct include dependencies are `asm/types.h`, `asm/ppc-opcode.h`, `linux/string.h`, `linux/kallsyms.h`, `asm/asm-compat.h`, `asm/inst.h`. Conditional compilation is visibly shaped by `CONFIG_PPC64`, `CONFIG_PPC64_ELF_ABI_V2`, `CONFIG_PPC64_ELF_ABI_V1`.

## Integration Points
The file integrates with tracing, static-call, alternative patching, kprobes/uprobes, exception diagnostics, or compiler hardening support, depending on which subsystem includes the header.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site. Patching and tracing headers are risky because incorrect offsets, barriers, or trampolines often fail only under concurrency, livepatch-like patching, or obscure exception paths.

## Test/Build Signals
The first build signal is whether the relevant configuration gates become active: `CONFIG_PPC64`, `CONFIG_PPC64_ELF_ABI_V2`, `CONFIG_PPC64_ELF_ABI_V1`. Signals include successful tracepoint generation, valid patched instruction sequences, correct stack-canary initialization, or clean probe single-stepping depending on the consumer. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `is_offset_in_branch_range`, `is_offset_in_cond_branch_range`, `create_branch`, `create_cond_branch`.
