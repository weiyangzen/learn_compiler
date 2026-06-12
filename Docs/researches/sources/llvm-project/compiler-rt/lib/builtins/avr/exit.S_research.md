# Research: sources/llvm-project/compiler-rt/lib/builtins/avr/exit.S

## Purpose
Provides a minimal AVR `_exit` implementation for freestanding/bare-metal programs that need a terminal symbol even though there is no operating-system process to return to.

## Important APIs/Data Structures
Exports `_exit` and `__stop_program`. `_exit` is the C/runtime-visible entry point; `__stop_program` is an infinite branch target used to halt execution.

## Control Flow
Control enters `_exit`, falls into `__stop_program`, and repeatedly jumps to itself with `rjmp __stop_program`. There is no status propagation, cleanup, or hardware shutdown sequence.

## Dependencies
No includes or external calls. It depends only on AVR assembly syntax and the ability to define global text symbols.

## Integration Points
Linked into AVR compiler-rt configurations to satisfy references from libc-like termination paths or generated code that calls `_exit` in freestanding environments.

## Risks
This is intentionally non-returning but does not disable interrupts or sleep the processor, so platform firmware may need stronger shutdown behavior elsewhere. Accidentally linking it in hosted environments would mask missing OS exit integration.

## Test/Build Signals
Build verification is symbol presence plus successful AVR assembly. Behavioral verification is simple: a program calling `_exit` should not return and should loop at `__stop_program`.
