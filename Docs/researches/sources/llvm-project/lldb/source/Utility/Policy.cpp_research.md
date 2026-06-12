# Research: sources/llvm-project/lldb/source/Utility/Policy.cpp

## Purpose
`Policy.cpp` implements dumping and current-value lookup for LLDB policy state. Policy objects capture debugger behavior toggles that can be stacked and inspected.

## Important APIs/data structures
The key types are `Policy` and `PolicyStack`. Important APIs include `PolicyStack::Current`, `Policy::Dump`, and `PolicyStack::Dump`. The policy fields include booleans such as whether unwinding from expressions is allowed.

## Control flow
`PolicyStack::Current` returns the top stack policy when present, otherwise a default `Policy`. `Policy::Dump` formats field values to a stream. `PolicyStack::Dump` prints each stacked policy, using `StreamString` and logging helpers when appropriate.

## Dependencies
The file depends on `Policy.h`, `LLDBLog.h`, `Log.h`, `Stream.h`, and `StreamString.h`.

## Integration points
Expression execution, debugger command policy, logging, and diagnostic dumps can inspect the current policy stack to explain or enforce behavior.

## Risks
Default policy behavior matters when the stack is empty; changes can alter expression/runtime behavior globally. Dump output is a debugging aid, so missing fields can hide policy state during troubleshooting.

## Test/build signals
`Policy.cpp` is part of `lldbUtility`. Tests should cover empty-stack defaults, top-of-stack selection, dump formatting, and behavior changes in callers that consume policy flags.
