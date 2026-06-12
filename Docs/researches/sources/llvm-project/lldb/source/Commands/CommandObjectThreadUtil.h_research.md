# Research: sources/llvm-project/lldb/source/Commands/CommandObjectThreadUtil.h

## Purpose
`CommandObjectThreadUtil.h` declares shared command base classes for thread-oriented commands. It separates common thread selection and dispatch mechanics from command-specific behavior.

## Important APIs/Data Structures
`CommandObjectIterateOverThreads` derives from `CommandObjectParsed` and requires subclasses to implement `HandleOneThread(lldb::tid_t, CommandReturnObject &)`. It exposes `BucketThread` for unique-stack grouping and maintains `m_success_return`, `m_unique_stacks`, and `m_add_return`.

The nested `UniqueStack` stores a `std::stack<lldb::addr_t>` of frame PCs plus mutable thread index IDs. Its ordering operator compares stack-frame sequences, allowing storage in `std::set`. `CommandObjectMultipleThreads` also derives from `CommandObjectParsed` and requires subclasses to implement `DoExecuteOnThreads` for a batch of thread IDs.

## Control Flow
The header defines the extension points. The `.cpp` implementation handles argument parsing and then calls either `HandleOneThread` repeatedly or `DoExecuteOnThreads` once. `UniqueStack::AddThread` mutates the thread index list after insertion into a set without affecting ordering because the set key is the frame stack.

## Dependencies
The header includes `lldb/Interpreter/CommandObjectMultiword.h` for command base classes and `<stack>` for unique stack storage. It relies on LLDB types such as `lldb::tid_t`, `lldb::addr_t`, `lldb::ReturnStatus`, `CommandInterpreter`, `Args`, `CommandReturnObject`, and LLVM `ArrayRef`.

## Integration Points
Subcommands in `CommandObjectThread.cpp` inherit these classes to get standard thread index argument descriptions and selection behavior. The types are also available to other command files that need thread iteration or batch thread operations.

## Risks
`UniqueStack` stores mutable thread IDs inside an ordered set element, which is intentional but relies on no code mutating `m_stack_frames` after insertion. Subclasses must respect the convention that returning `false` stops iteration and that errors should be recorded in `CommandReturnObject`.

## Test/Build Signals
Compile signals include correct inheritance from `CommandObjectParsed` and availability of LLDB/LLVM type declarations. Behavioral coverage comes indirectly from commands that inherit these helpers, especially backtrace unique-stack grouping and trace stop batch execution.
