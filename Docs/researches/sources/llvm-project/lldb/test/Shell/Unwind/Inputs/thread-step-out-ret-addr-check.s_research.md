# Research: sources/llvm-project/lldb/test/Shell/Unwind/Inputs/thread-step-out-ret-addr-check.s

## Purpose
Assembly fixture for `thread step-out` safety when a nonstandard return address points into non-executable stack memory.

## Important APIs/Data Structures
Defines `asm_main` and `nonstandard_stub`; `asm_main` places a stack pointer as a synthetic return address and jumps to the stub.

## Control Flow
The stub reads and modifies stack memory, adjusts `%rsp`, and returns. Parent LLDB tests attempt step-out and ensure LLDB checks executable memory before planting a breakpoint at the apparent return address.

## Dependencies
Depends on x86_64 assembly and parent debugger commands for `thread step-out`.

## Integration Points
Targets LLDB stepping logic and return-address validation independent of normal compiler prologues.

## Risks
Without the executable-memory check, LLDB could try to write a breakpoint to stack memory. Stack layout is intentionally unusual.

## Test/Build Signals
No local RUN lines; parent tests verify step-out failure/safety behavior.
