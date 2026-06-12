# Research: sources/llvm-project/lldb/source/Expression/Materializer.cpp

## Purpose

`Materializer.cpp` builds and tears down the in-memory struct passed to LLDB expressions. It materializes persistent variables, local variables, value objects, result slots, symbols, and registers into a layout the expression can access, then dematerializes side effects and persistent results after execution.

## Important APIs and Data Structures

- `Materializer::AddStructMember()` lays out entities with alignment and updates total struct size.
- Entity implementations include `EntityPersistentVariable`, `EntityVariableBase`, `EntityVariable`, `EntityValueObject`, `EntityResultVariable`, `EntitySymbol`, and `EntityRegister`.
- Public adders include `AddPersistentVariable()`, `AddVariable()`, `AddValueObject()`, `AddResultVariable()`, `AddSymbol()`, and `AddRegister()`.
- `Materializer::Materialize()` returns a `Dematerializer`, and `Dematerializer::Dematerialize()` or `Wipe()` completes or abandons the lifecycle.

## Control Flow

During setup, language expression code adds entities in struct order. Each entity stores its offset from `AddStructMember()`. `Materialize()` checks for an existing active dematerializer, resolves an execution scope, creates a new dematerializer, and invokes each entity's `Materialize()` method to write pointers or data into the struct memory.

Persistent variables allocate or reuse backing storage and write their live address into the struct. Frame variables and value objects either write an existing address, dereference references, or create temporary mirror allocations for addressless values. Result variables allocate or point at the storage where expression output will be written, then dematerialize into a persistent expression variable. Symbols write resolved load or file addresses. Registers copy register bytes into the struct and write them back only if changed. Dematerialization walks entities in order and finally wipes temporary allocations and invalidates the dematerializer.

## Dependencies

The implementation depends on `IRMemoryMap`, `ExpressionVariable` flags, `PersistentExpressionState`, `CompilerType`, `ValueObjectConstResult`, `ValueObjectVariable`, symbols, variables, execution contexts, stack frames, threads, register contexts, `RegisterValue`, byte-order-aware data extractors, target scratch type systems, and expression logging.

## Integration Points

`LLVMUserExpression` uses `Materializer` immediately before execution and dematerializes afterward. Language parsers decide which variables, symbols, registers, and result slots to add. `IRMemoryMap` supplies all temporary or persistent storage. Persistent expression state receives dematerialized result variables and updated persistent variables for later expressions and REPL sessions.

## Risks

The file encodes many ownership and lifetime distinctions through `ExpressionVariable` flags such as `EVNeedsAllocation`, `EVKeepInTarget`, `EVNeedsFreezeDry`, `EVIsLLDBAllocated`, and `EVIsProgramReference`; incorrect flag transitions can leak target memory, lose persistent values, or keep pointers into expired expression stack storage. Addressless variables require temporary allocations and accurate type size/alignment. Register dematerialization must avoid writing unchanged or unwritable registers. The single-active-dematerializer guard is essential because overlapping materializations would share entity state.

## Test/Build Signals

Build signals include successful compilation against value-object, type-system, register, and expression-variable APIs. Runtime signals include expression tests that read and modify locals, references, persistent variables, registers, symbols, and result variables; REPL persistence; optimized-out variable diagnostics; memory leak/deallocation checks; and target architectures with different pointer sizes, byte orders, and register sizes.
