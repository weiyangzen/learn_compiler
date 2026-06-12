# Research: sources/gcc/libgo/runtime/stack.c

## Purpose
This file implements GC-oriented stack scanning support for libgo. It can scan either via split-stack segment walks or contiguous-stack ranges, and it can delegate to unwind-based stack maps when that capability is enabled.

## Important APIs/data structures
- `doscanstack(G *gp, void *gcw)`: public stack scan entrypoint.
- `doscanstack1`: non-inlined worker after register flushing.
- `scanstackblock(uintptr addr, uintptr size, void *gcw)`: Go-side callback for raw memory scanning.
- `onCurrentStack(uintptr p)`: stack-membership query.
- `runtime_usestackmaps`: global flag determining whether unwind stack maps are active.
- Split-stack helpers `__splitstack_find` and `__splitstack_find_context`.

## Control flow
`doscanstack` first forces registers onto the stack with `__builtin_unwind_init` and `flush_registers_to_secondary_stack` when stack maps are not in use, then calls `doscanstack1`. In split-stack mode, `doscanstack1` either invokes `scanstackwithmap` for supported contexts or enumerates stack segments using live context (`__splitstack_find`) or a saved goroutine context (`__splitstack_find_context` / syscall-saved fields). In contiguous-stack mode it computes the active ranges from `gcinitialsp`, `gcstacksize`, `gcnextsp`, and any secondary stack, then passes those spans to `scanstackblock`.

`onCurrentStack` mirrors the same layout logic, checking whether an arbitrary pointer falls inside the current goroutine’s primary or secondary stack ranges.

## Dependencies
- `runtime.h` for goroutine fields and stack-map hooks.
- Split-stack runtime when `USING_SPLIT_STACK` is enabled.
- Go-side `scanstackwithmap` and `scanstackblock` helpers.

## Integration points
- Called by GC stack scanning logic.
- Works with `proc.c`’s saved goroutine stack metadata during syscalls, signals, or stopped-world scanning.
- Uses unwind-based stack maps from `go-unwind.c` when available.

## Risks
- Stack scanning correctness is safety-critical for GC; bad bounds mean missed roots or false retention.
- Dual support for split stacks, contiguous stacks, and optional secondary stacks adds target-specific edge cases.
- Assertions around signal-stack unwinding show that unwind-based scanning only works in carefully constrained situations.

## Test/build signals
- Build behavior depends on `USING_SPLIT_STACK`.
- The explicit `-fno-optimize-sibling-calls` pragma signals sensitivity to call shape when capturing unwind state.
- Validation is indirect through GC correctness and stack-map probing, not dedicated unit tests.
