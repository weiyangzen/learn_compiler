# Research: sources/llvm-project/lldb/source/Commands/CommandObjectThreadUtil.cpp

## Purpose
`CommandObjectThreadUtil.cpp` implements reusable base classes for LLDB commands that operate on one or more threads. It centralizes parsing of thread index arguments, `all` selection, unique stack grouping, and dispatch to subclass hooks.

## Important APIs/Data Structures
`CommandObjectIterateOverThreads` handles commands that run once per selected thread through the virtual `HandleOneThread(lldb::tid_t, CommandReturnObject &)`. `CommandObjectMultipleThreads` handles commands that need the full selected thread-id set at once through `DoExecuteOnThreads(Args &, CommandReturnObject &, llvm::ArrayRef<lldb::tid_t>)`.

The implementation uses `Process`, `Thread`, `ThreadList`, `ThreadSP`, `CommandReturnObject`, and `Stream`. Unique stack grouping uses `CommandObjectIterateOverThreads::UniqueStack`, a `std::set<UniqueStack>`, and a stack of frame PCs gathered from `StackFrame::GetStackID().GetPC()`.

## Control Flow
Both constructors add a repeated `eArgTypeThreadIndex` argument list. `CommandObjectIterateOverThreads::DoExecute` defaults to the current thread when no arguments are supplied. With a single `all` argument it gathers all process thread IDs. With `unique` it gathers all thread IDs and groups them by stack PC sequence before printing one representative stack per bucket. Otherwise it parses thread index arguments under the thread-list mutex and resolves them to thread IDs.

For normal iteration, it invokes `HandleOneThread` for each ID and optionally inserts blank lines. For unique-stack mode, it calls `BucketThread` for each thread, prints the grouped thread index IDs, then calls `HandleOneThread` on the representative thread. `CommandObjectMultipleThreads::DoExecute` similarly resolves no-argument, explicit-index, and `all` cases, then calls `DoExecuteOnThreads` once with the collected IDs.

## Dependencies
The file depends on `CommandObjectThreadUtil.h`, `CommandReturnObject`, `Process`, and `Thread`. It also uses LLVM string conversion (`llvm::to_integer`) and LLDB's thread-list locking and iteration APIs.

## Integration Points
This utility layer is used by thread subcommands in `CommandObjectThread.cpp`, including `thread backtrace`, `thread info`, `thread exception`, `thread siginfo`, `thread plan list`, `thread trace dump info`, and `thread trace stop`. It gives these commands consistent thread argument behavior and error messages.

## Risks
Thread lists can change while commands run. The implementation collects `tid_t` values instead of retaining `ThreadSP` objects to reduce deadlock risk during work that may trigger JIT or other thread-list interactions, but later lookup can still fail if a thread disappears. Unique-stack grouping compares only PC stacks, so two threads with equal PCs but different inline/source state are grouped together. `CommandObjectMultipleThreads` treats `all` only when it is the first argument and does not accept `unique`.

## Test/Build Signals
Useful tests should cover no-argument defaulting, explicit thread index parsing, invalid indexes, `all`, `unique`, thread disappearance handling, and subclass early termination. Build signals include virtual method signature compatibility with subclasses and availability of `Process::Threads()` and thread-list locking APIs.
