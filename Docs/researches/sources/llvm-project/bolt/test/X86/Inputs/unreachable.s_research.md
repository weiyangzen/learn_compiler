# Research: sources/llvm-project/bolt/test/X86/Inputs/unreachable.s

## Purpose
This assembly fixture creates functions with deliberately unreachable instructions around jumps and exception-handling regions so BOLT can be tested against dead code in ordinary and landing-pad control flow.

## Important APIs/Data Structures
The important symbols are `bar`, `foo`, and `_start`. `foo` carries `.cfi_startproc`, `.cfi_personality`, `.cfi_lsda`, EH begin/end labels, landing pad labels, and a `.gcc_except_table` LSDA.

## Control Flow
`bar` allocates and throws an integer exception, then contains an unreachable store. `foo` mutates an incoming value, jumps over dead decrements, calls `bar`, catches through `.L7`, and has another jump-created unreachable path inside the catch handling.

## Dependencies
The fixture depends on x86-64 assembly, C++ ABI exception symbols such as `__cxa_allocate_exception`, `__cxa_throw`, `__cxa_begin_catch`, `__cxa_end_catch`, `_ZTIi`, and `__gxx_personality_v0`.

## Integration Points
It feeds BOLT tests that parse EH metadata and build CFGs while pruning or tolerating unreachable blocks.

## Risks
Incorrect reachability handling could leave stale basic blocks in LSDA ranges, corrupt CFI association, or mis-handle labels that exist only to model exception paths.

## Test/Build Signals
Successful assembly/linking and BOLT CFG construction without EH parse errors are the primary signals; any test using it should inspect preserved LSDA and landing-pad semantics.

