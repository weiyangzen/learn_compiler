# Research: sources/llvm-project/bolt/test/runtime/X86/exceptions-lpstart-zero.s

## Purpose
This X86 assembly test checks that BOLT handles LSDA tables whose LPStart encoding is not omitted and whose LPStart value is zero.

## Important APIs and Data Structures
Important structures are `main`, `.gcc_except_table`, `GCC_except_table0`, `.Lexception0`, call-site entries, and C++ EH runtime calls such as `__cxa_throw` and `__cxa_begin_catch`.

## Control Flow
The function throws an integer and catches it, while the hand-edited exception table uses `udata4` LPStart and `sdata4` call-site encoding. The test runs BOLT and then executes the rewritten binary.

## Dependencies
It depends on clang++/libc++ or libstdc++ EH runtime, x86_64 assembly, BOLT LSDA parsing, and Linux execution.

## Integration Points
It integrates BOLT exception metadata parsing with non-default DWARF EH encodings.

## Risks
If BOLT treats zero LPStart as omitted or mishandles relative landing-pad addresses, exception dispatch can fail after rewriting.

## Test/Build Signals
Signals are successful BOLT rewrite and successful runtime completion of `%t.exe.bolt`.
