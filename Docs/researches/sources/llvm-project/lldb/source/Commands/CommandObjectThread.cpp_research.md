# Research: sources/llvm-project/lldb/source/Commands/CommandObjectThread.cpp

## Purpose
`CommandObjectThread.cpp` implements LLDB's top-level `thread` multiword command and most of its subcommands. It covers thread inspection (`backtrace`, `list`, `info`, `exception`, `siginfo`), control-flow commands (`continue`, `step-in`, `step-over`, `step-out`, instruction stepping, scripted stepping, `until`, `return`, `jump`), thread plan management, and per-thread trace commands.

## Important APIs/Data Structures
The file defines many command classes derived from `CommandObjectParsed`, `CommandObjectRaw`, `CommandObjectIterateOverThreads`, `CommandObjectMultipleThreads`, `CommandObjectMultiword`, and `CommandObjectTraceProxy`. Key option holders include `CommandObjectThreadBacktrace::CommandOptions`, `ThreadStepScopeOptionGroup`, `CommandObjectThreadUntil::CommandOptions`, `CommandObjectThreadSelect::OptionGroupThreadSelect`, `CommandObjectThreadInfo::CommandOptions`, `CommandObjectThreadReturn::CommandOptions`, `CommandObjectThreadJump::CommandOptions`, trace dump option classes, and `CommandObjectThreadPlanList::CommandOptions`.

Execution is driven through LLDB target APIs such as `Process::Resume`, `Process::ResumeSynchronous`, `Thread::QueueThreadPlanForStepInRange`, `QueueThreadPlanForStepOverRange`, `QueueThreadPlanForStepOut`, `QueueThreadPlanForStepSingleInstruction`, `QueueThreadPlanForStepUntil`, `QueueThreadPlanForStepScripted`, `Thread::GetStatus`, `Thread::ReturnFromFrame`, `Thread::JumpToLine`, `ThreadList::FindThreadByIndexID`, and `ThreadList::FindThreadByID`. Trace subcommands use `Trace`, `TraceCursor`, `TraceDumper`, and `TraceDumperOptions`.

## Control Flow
`CommandObjectMultiwordThread` registers all `thread` subcommands in its constructor. Each subcommand parses its own options through generated tables from `CommandOptions.inc` and performs command-specific validation before touching process state.

`thread backtrace` iterates over selected threads via `CommandObjectIterateOverThreads`. It supports normal frame display, unique-stack grouping, extended backtraces through `SystemRuntime`, and provider-specific frame-list dumping through `Thread::GetFrameListByIdentifier`.

Stepping commands share `CommandObjectThreadStepWithTypeAndScope`. The command selects a thread, validates scripted-step classes or end-line constraints, creates the appropriate `ThreadPlan`, marks it controlling and non-discardable, optionally applies an iteration count, selects the thread, then resumes synchronously or asynchronously.

`thread continue`, `thread until`, `thread return`, and `thread jump` are direct process/thread mutation commands. They validate process state or selected frame context, queue or perform the requested operation, and update `CommandReturnObject` with process-state status. Thread-plan commands list, discard, and prune plan state through `Process` and `Thread` helpers. Per-thread trace commands resolve threads, create trace cursors, and delegate output to `TraceDumper` or trace plugin commands.

## Dependencies
This file depends on command infrastructure (`CommandInterpreter`, `CommandReturnObject`, `Options`, `OptionGroupPythonClassWithDict`), target execution state (`Process`, `Thread`, `ThreadPlan`, `RegisterContext`, `Target`), symbol/debug-info structures (`CompileUnit`, `Function`, `LineEntry`, `LineTable`, `Block` through included symbol context use), runtime extension points (`SystemRuntime`, `PluginManager`), trace infrastructure (`Trace`, `TraceDumper`, `TraceCursor`), and value display (`ValueObject`). It also uses `CommandObjectThreadUtil` for thread iteration helpers and `CommandObjectTrace` for trace proxy behavior.

## Integration Points
The constructor exposes the command surface to LLDB by loading subcommands under `thread`. It integrates with generated option definitions in `CommandOptions.inc`, LLDB completion callbacks for thread indexes and thread plans, process resume semantics, thread plan stacks, scripted stepping through the debugger script interpreter, frame provider chains, and trace plugins. The `thread trace export` command loads exporter subcommands dynamically through `PluginManager::GetTraceExporterCallbacks`.

## Risks
Several commands mutate live process state, so stale thread/frame references and resume races are real risks. The implementation avoids some deadlock cases by collecting thread IDs rather than retaining `ThreadSP` objects during iteration, but commands still rely on thread lookup after parsing. Backtrace provider mode explicitly blocks use while a scripted frame provider is active to avoid recursive provider construction. `thread jump` can set the PC directly or jump to source lines, so invalid destinations and force behavior can produce surprising execution. Trace dump continuation stores `m_last_id` in the command object, so repeated command behavior depends on object lifetime and previous dump state.

## Test/Build Signals
Compile coverage should catch option table mismatches, missing includes, and signature drift against `Thread`, `Process`, and `Trace` APIs. Runtime tests should exercise thread argument parsing, `all` and `unique` backtraces, provider backtrace ranges, sync and async stepping, plan list/discard/prune, `thread return` expression and expression-unwind paths, source and address `thread jump`, and trace dump continuation/output-file modes. The command requires process/thread/frame state for many paths, so LLDB API or lit tests need launched paused processes and traced targets for trace subcommands.
