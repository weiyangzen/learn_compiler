# Research: sources/linux/arch/loongarch/kernel/unwind.c

## Purpose
This file provides the generic fallback stack-stepper used when the selected unwinder cannot derive structured frame metadata. It scans raw stack words looking for plausible kernel text return addresses.

## Important APIs/Data Structures
The only exported logic here is `default_next_frame(struct unwind_state *state)`. It operates on `struct unwind_state` and `struct stack_info`, using `state->sp`, `state->pc`, `info->end`, and `info->next_sp`.

## Control Flow
The function first stops on `unwind_done(state)`. It then linearly advances the stack pointer by word size, reads each candidate return address, normalizes it with `unwind_graph_addr()`, and accepts the first value that passes `__kernel_text_address()`. If a stack segment is exhausted it jumps to `info->next_sp` and repeats after `get_stack_info()`.

## Dependencies
It depends on the unwind core declarations in `<asm/unwind.h>` plus ftrace graph return-address rewriting through `unwind_graph_addr()`. It also assumes `get_stack_info()` can safely describe chained stack segments.

## Integration Points
`unwind_guess.c` and `unwind_prologue.c` call this helper when they fall back to the guess-based strategy. Any caller gets a low-confidence but architecture-local unwinding path without ORC metadata.

## Risks
This is heuristic unwinding, so false positives are possible if random stack data resembles a kernel text address. It also skips semantic validation of frame layout, which means traces can become unreliable across interrupt boundaries or corrupted stacks.

## Test/Build Signals
There are no direct self-tests in the file. The main signals are whether stack traces remain usable in configurations that disable ORC/prologue-specific unwinding and whether ftrace graph traces unwind correctly.
