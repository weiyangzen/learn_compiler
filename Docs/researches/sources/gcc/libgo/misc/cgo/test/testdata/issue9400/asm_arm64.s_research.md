# Research: sources/gcc/libgo/misc/cgo/test/testdata/issue9400/asm_arm64.s

## Purpose
This assembly fixture is part of the issue 9400 signal/stack-clobber regression. It rewinds the current stack pointer, coordinates with a shared `Baton`, and waits for another thread to perform `setgid`, stressing signal delivery and stack safety on this architecture.

## Important APIs/Data Structures
The important entry point is `RewindAndSetgid`, with architecture-specific helper labels like storeloop, loop. Most variants also access the Go symbol `Baton` from `textflag.h`-style assembler syntax.

## Control Flow
Each variant raises the effective stack pointer by `1024*8` bytes so later stack activity overwrites the caller’s test pattern, stores a request into `Baton`, spins until another thread clears the flag, then restores the stack pointer and returns. Some architectures use explicit atomic/CAS loops or memory-order instructions such as `SYNC`, `FENCE`, `LDAXRW`, or `PAUSE` to coordinate the handshake safely.

## Dependencies
It depends on Go assembler support via `textflag.h`, the Go test’s global `Baton` symbol, and architecture-specific instruction availability. Build tags keep each variant tied to the intended architecture and `gc` assembler mode.

## Integration Points
The Go cgo test harness calls `RewindAndSetgid` to validate that stack rewinding and signal-sensitive syscalls do not break the runtime’s expectations on different architectures.

## Risks
These files are extremely ABI- and assembler-syntax-sensitive. Any change in register conventions, stack alignment rules, or Go assembler syntax for a port can break the test in ways that are hard to diagnose.

## Test/Build Signals
The natural validation path is the cgo test that compiles this fixture and checks the cross-language behavior it encodes.
