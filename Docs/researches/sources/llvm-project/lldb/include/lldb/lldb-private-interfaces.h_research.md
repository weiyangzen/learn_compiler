# Research: sources/llvm-project/lldb/include/lldb/lldb-private-interfaces.h

## Purpose
`lldb-private-interfaces.h` defines internal function-pointer and callback signatures used for LLDB plugin registration, factory creation, breakpoint/watchpoint callbacks, trace support, and debugger lifecycle hooks.

## Important APIs/Data Structures
Important typedefs include creation factories for ABI, architecture, disassembler, dynamic loader, JIT loader, object container/file, operating system, language/runtime, platform, process, protocol server, register type builder, script interpreter, symbol file/vendor/locator, unwind assembly, memory history, instrumentation runtime, type system, REPL, scripted interfaces, highlighters, and trace providers. It also defines `BreakpointHitCallback`, `WatchpointHitCallback`, thread-plan callbacks, `ComparisonFunction`, and `DebuggerInitializeCallback`.

## Control Flow
The file has no implementation control flow. It establishes callable signatures that plugin managers and subsystem registries invoke elsewhere.

## Dependencies
It includes `lldb-enumerations.h`, `lldb-forward.h`, `lldb-private-enumerations.h`, and `lldb-types.h`, plus standard `<memory>`, `<set>`, and `<vector>`. It forward-declares `llvm::json::Object` and `llvm::json::Value`.

## Integration Points
This is a key integration layer between LLDB core and plugin implementations. Plugin registration code can store these function pointers, then call them to instantiate architecture-specific or language-specific services. Trace bundle/live-process creation also enters through these signatures.

## Risks
Signature changes have wide ABI and source impact because plugin implementations must match exactly. Ownership conventions vary between raw pointers, `shared_ptr`, `unique_ptr`, `optional`, and `llvm::Expected`; mismatches can cause leaks, premature destruction, or lost error detail.

## Test/Build Signals
Compile-time failures in plugin registration are the first signal. Runtime signals include plugin discovery succeeding but factory calls returning null, bad ownership behavior, missing command objects, or trace creation errors.
