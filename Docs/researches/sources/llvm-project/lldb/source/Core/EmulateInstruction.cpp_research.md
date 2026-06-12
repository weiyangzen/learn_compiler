# Research: sources/llvm-project/lldb/source/Core/EmulateInstruction.cpp

## Purpose
`EmulateInstruction.cpp` implements shared infrastructure for LLDB instruction emulators. It provides plugin discovery, register and memory callback plumbing, default and `StackFrame`-backed accessors, context diagnostics, instruction address setup, register-number selection helpers, PC read/write helpers, and the generic single-step breakpoint prediction flow built on top of an emulator.

## Important APIs/Data Structures
- `EmulateInstruction::FindPlugin` queries `PluginManager` for a named emulator plugin or walks all emulator creation callbacks until one supports the requested `ArchSpec` and `InstructionType`.
- `EmulateInstruction` stores architecture, opcode, current instruction address, a caller-owned baton, and callback pointers for memory/register reads and writes.
- `EmulateInstruction::Context` describes why an emulator is reading/writing state, with `Context::Dump` printing operation type plus optional operands such as register-plus-offset, immediate, address, or ISA metadata.
- Frame-backed callbacks (`ReadMemoryFrame`, `WriteMemoryFrame`, `ReadRegisterFrame`, `WriteRegisterFrame`) adapt a `StackFrame` baton to `Process` memory and `RegisterContext` register APIs.
- Default callbacks (`ReadMemoryDefault`, `WriteMemoryDefault`, `ReadRegisterDefault`, `WriteRegisterDefault`) are diagnostic stubs that print operations to stdout and synthesize predictable register/memory values.
- `GetBestRegisterKindAndNumber` prefers Generic, DWARF, LLDB, EHFrame, then ProcessPlugin register numbering, and `GetInternalRegisterNumber` converts that choice through a `RegisterContext`.
- `SingleStepBreakpointLocationsPredictor` owns an emulator and returns expected breakpoint locations using `ReadInstruction`, `EvaluateInstruction`, `ReadPC`, opcode size, and `GetLastInstrSize`.

## Control Flow
Plugin lookup starts with either an explicit plugin name or the registered emulator callback list; creation stops at the first non-null emulator. Normal state access flows through `ReadRegister`, `WriteRegister`, `ReadMemory`, and `WriteMemory`, which validate that the relevant callback exists and then delegate to the caller-provided callback with `this`, the baton, and contextual information.

Unsigned register and memory helpers add typed convenience around those callbacks: register helpers resolve a `RegisterInfo` first, while memory helpers use `DataExtractor` and the emulator byte order/address size for reads and `StreamString` binary formatting for writes. `SetInstruction` stores the opcode and resolves the instruction address to a target load address when possible, falling back to file address.

Single-step prediction first attempts to read and emulate the current instruction. If reading the instruction fails, it falls back to `GetNextInstructionAddress` using the last instruction size and current PC. If emulation runs, it compares the entry PC with the post-emulation PC: a successful emulation must advance/change PC, a failed emulation with unchanged PC advances by opcode byte size, and a failed emulation that already changed PC is treated as unrecoverable.

## Dependencies
This file depends heavily on LLDB Core, Target, Symbol, Host, and Utility layers: `Address`, `Opcode`, `PluginManager`, `UnwindPlan`, `Process`, `RegisterContext`, `StackFrame`, `RegisterValue`, `DataExtractor`, `Stream`, and `Status`. It also uses LLVM support types such as `llvm::Expected`, `llvm::createStringError`, and `StringRef`.

## Integration Points
Architecture-specific instruction emulators plug in through `PluginManager::GetEmulateInstructionCreateCallbacks` and must implement the virtual emulator operations used here, such as register metadata lookup, `ReadInstruction`, `EvaluateInstruction`, opcode sizing, and predictor creation. Unwinding and stepping code can use `CreateFunctionEntryUnwind`, `ReadPC`, `WritePC`, and `CreateBreakpointLocationPredictor`. The frame-backed callbacks are the bridge for emulating against a live or stopped `StackFrame` without each emulator needing to know process/register-context plumbing.

## Risks
- Several helpers assume callbacks are present. `ReadMemoryUnsigned` and `WriteMemoryUnsigned` call memory callbacks directly rather than first checking for null, so callers must configure callbacks before using those helpers.
- Default callbacks are diagnostic stubs, not faithful process state; using them in production emulation would mask missing integration with fabricated values like `0xdeadbeef`.
- Baton type is unchecked. The frame callbacks cast `void *` to `StackFrame *`, so incorrect baton ownership or type produces undefined behavior.
- Single-step prediction relies on architecture emulators updating PC consistently. If an emulator modifies PC before failing, prediction returns an error because the next breakpoint would be ambiguous.
- `WriteMemoryUnsigned` writes through a formatted stream; byte-order and byte-size handling must remain compatible with `StreamString` binary behavior.

## Test/Build Signals
Build coverage should compile LLDB Core with emulator plugins and target/register headers. Runtime signals include LLDB stepping tests, architecture emulator unit tests, unwind-plan tests, and any test that validates software single-step breakpoint placement. Useful failure indicators are inability to resolve emulator plugins, null callback crashes, wrong PC after emulation, incorrect register-kind conversion, or stepping into the wrong instruction after unsupported opcodes.
