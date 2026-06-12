# Research: sources/llvm-project/lldb/source/Plugins/Trace/intel-pt/CommandObjectTraceStartIntelPT.h

## Purpose
Declares the Intel PT trace-start command objects and their option state. It separates thread-scoped and process-scoped trace start commands while sharing utility parsing for byte-size expressions.

## Important APIs/data structures
- `CommandObjectThreadTraceStartIntelPT`: derives from `CommandObjectMultipleThreads` and owns thread trace-start options.
- `CommandObjectProcessTraceStartIntelPT`: derives from `CommandObjectParsed` and owns process trace-start options.
- Nested `CommandOptions` classes implement `SetOptionValue`, `OptionParsingStarting`, and `GetDefinitions`.
- `ParsingUtils::ParseUserFriendlySizeExpression`: declared reusable parser for command byte-size fields.

## Control flow
The constructors configure command names, help text, syntax, and required command flags such as process launched and paused. Execution functions are implemented in the `.cpp` file and use parsed option members.

## Dependencies
Includes the generic trace command base, `TraceIntelPT`, command interpreter/return types, and standard optional support. It relies on generated option definitions at implementation time.

## Integration points
Used by the Intel PT plugin command registration path to expose trace-start commands. The option fields map to `TraceIntelPT::Start` overloads and remote tracing configuration packets.

## Risks
The command help text and option fields must stay synchronized with generated TableGen definitions and `TraceIntelPT::Start` signatures. Process-scoped options include policy knobs such as per-CPU tracing and cgroup filtering that affect trace completeness and overhead.

## Test/build signals
Header build validates inheritance and command API signatures. Command-line tests should verify thread selection behavior, process command flags, and option availability generated from TableGen.
