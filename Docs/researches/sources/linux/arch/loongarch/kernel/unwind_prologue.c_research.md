# Research: sources/linux/arch/loongarch/kernel/unwind_prologue.c

## Purpose
This file implements a prologue-analysis unwinder for LoongArch by decoding function stack allocation and return-address save patterns directly from instructions. It exists as a metadata-free unwinding strategy that is stronger than raw stack guessing.

## Important APIs/Data Structures
The public surface is `unwind_start()`, `unwind_next_frame()`, and `unwind_get_return_address()`. Internally it relies on `struct unwind_state`, `struct stack_info`, `union loongarch_instruction`, `kallsyms_lookup_size_offset()`, and helpers such as `is_stack_alloc_ins()`, `is_ra_save_ins()`, and `is_branch_ins()`.

## Control Flow
`unwind_by_prologue()` first handles special reset mode for exception/ftrace fixups, then locates the current function bounds via kallsyms, scans forward for stack allocation, and scans the active prologue for an RA save slot before reconstructing the caller PC and SP. `next_frame()` retries across chained stack segments and IRQ frames, and `unwind_start()` downgrades to `UNWINDER_GUESS` if the initial PC is not kernel text.

## Dependencies
It depends on kallsyms for function extents, LoongArch instruction classifiers from `<asm/inst.h>`, exception vector layout from `<asm/setup.h>`, and ftrace entry-point knowledge when dynamic ftrace is enabled. It also knows architecture-specific unwind hints for several exception classes.

## Integration Points
This backend plugs into the same exported unwind API as the ORC and guess unwinders. It bridges exception handlers and ftrace trampolines through `unwind_state_fixup()`, making it more usable on entry code than a naive prologue scanner would be.

## Risks
The algorithm assumes canonical compiler-generated prologues; hand-written assembly, aggressive optimization, or unconventional frame setup can break it. Leaf functions and partially executed prologues are handled heuristically, so traces may still degrade or silently switch to guess-based behavior.

## Test/Build Signals
A successful build requires kallsyms and instruction-decoding helpers to stay aligned with compiler output. Runtime validation comes from backtrace quality on kernels built without ORC and from correct unwinding across exception/ftrace entry sequences.
