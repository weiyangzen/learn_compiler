# Research: sources/llvm-project/bolt/test/X86/Inputs/tailcall.s

## Purpose
This assembly fixture tests chains of direct tail calls. It contains a normal `main` call to `foo`, then `foo` tail-jumps to `bar`, and `bar` tail-jumps to `baz`.

## Important APIs/Data Structures
The visible functions are `main`, `foo`, `bar`, and `baz`. `main` calls `foo`, calls `puts@PLT` with an immediate string address, and returns. `foo` uses `jmp bar`; `bar` uses `jmp baz`; `baz` returns.

## Control Flow
`main` allocates stack space, calls `foo`, prints through `puts@PLT`, clears `%eax`, restores the stack, and returns. The call to `foo` ultimately executes `baz` because `foo` and `bar` are tail-call trampolines.

## Dependencies
The file depends on x86-64 call, jump, and return semantics plus dynamic linkage for `puts@PLT`. BOLT must recognize interprocedural jumps as tail calls.

## Integration Points
This input integrates with BOLT call graph construction, tail-call chain recognition, PLT call handling, and function layout. It verifies that functions connected only by jumps remain distinct symbols.

## Risks
Merging `foo`, `bar`, and `baz` into one function would corrupt symbol and call graph information. Failing to identify tail calls can also make profile propagation and layout decisions inaccurate.

## Test/Build Signals
Signals include successful assembly/linking with `puts`, BOLT preserving separate function symbols, and CFG/call graph output showing a tail-call chain from `foo` to `bar` to `baz`.
