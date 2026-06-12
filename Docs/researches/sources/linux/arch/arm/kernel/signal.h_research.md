# Research: sources/linux/arch/arm/kernel/signal.h

## Purpose
This header defines the ARM in-memory layout of classic and realtime signal frames shared by signal setup/restore code and assembly trampoline layout code.

## Important APIs/data structures
- `struct sigframe`: contains `struct ucontext` plus `retcode[4]` trampoline words.
- `struct rt_sigframe`: embeds `struct siginfo` plus an inner `struct sigframe`.
- `get_signal_page()` declaration: exposes the sigpage allocator implemented in `signal.c`.

## Control flow
There is no executable logic. The layout is consumed directly by `signal.c` when copying signal context to and from userspace and by `sigreturn_codes.S`/offset macros when positioning FDPIC or sigreturn trampoline fragments.

## Dependencies
- Pulls in ARM user context layout from `<asm/ucontext.h>`.
- Implicitly depends on assembler offset generation staying in sync with these structures.

## Integration points
- Used by `signal.c`.
- Indirectly referenced by `sigreturn_codes.S` through generated offsets like `SIGFRAME_RC3_OFFSET` and `RT_SIGFRAME_RC3_OFFSET`.

## Risks
- Any layout drift is an ABI break for signal delivery and sigreturn.
- Small changes here can silently invalidate assembly offsets and userspace expectations.

## Test/build signals
- Build signal comes from offset generation and signal code compiling cleanly.
- Runtime signal is correct signal frame parsing and return behavior for both classic and realtime signals.
