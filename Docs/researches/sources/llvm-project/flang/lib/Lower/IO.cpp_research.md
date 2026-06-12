# Research: sources/llvm-project/flang/lib/Lower/IO.cpp

## Purpose

`IO.cpp` lowers parsed Fortran IO statements into FIR/MLIR calls to the Flang IO runtime. It covers basic file-positioning statements, `OPEN`/`CLOSE`/`WAIT`, formatted and unformatted data transfers for `READ`, `WRITE`, and `PRINT`, namelist IO, internal-file IO, `INQUIRE`, IO implied-do loops, IO condition handling, and auxiliary runtime metadata such as namelist groups and non-type-bound defined IO procedure tables.

## Important APIs/Data Structures

- `newIOTable` is a compile-time tuple mapping IO runtime keys to runtime function names and type builders. Helper templates `getName`, `getTypeModel`, and direct `fir::runtime::getIORuntimeFunc<mkIOKey(...)>` calls use this table.
- `ConditionSpecInfo` records `IOSTAT`, `IOMSG`, `ERR`, `END`, and `EOR` state and has predicates for specifier-only conditions, transfer conditions, and all condition specifiers. It also tracks `bigUnitIfOp`, the conditional path created when a unit number is wider than the runtime unit type.
- `DefinedIoProcMap` maps derived type symbols to non-type-bound defined IO descriptors collected from semantics.
- Public lowering entry points include `genBackspaceStatement`, `genEndfileStatement`, `genFlushStatement`, `genRewindStatement`, `genOpenStatement`, `genCloseStatement`, `genWaitStatement`, `genPrintStatement`, `genWriteStatement`, `genReadStatement`, and `genInquireStatement`.
- Internal helpers select runtime routines: `getOutputFunc`, `getInputFunc`, and `getBeginDataTransferFunc`.
- Descriptor and metadata helpers include `getNonTbpDefinedIoTableAddr`, `getNamelistGroup`, `genNamelistIO`, `global` creation via `FirOpBuilder`, and runtime layout construction using `mlir::TupleType`, `fir::SequenceType`, and `fir::InsertValueOp`.
- Specifier helpers include `genIOOption` specializations, `threadSpecs`, `genIOGetVar`, `lowerErrorSpec`, `genConditionHandlerCall`, `genIOUnitNumber`, and `genIOUnit`.

## Control Flow

Basic IO statements share `genBasicIOStmt`: collect error-condition specifiers, begin the runtime IO statement with unit/file/line arguments, enable condition handlers, thread remaining specifiers through runtime `Set...` calls, then call `genEndIO`.

`genOpenStatement` chooses `BeginOpenUnit` or `BeginOpenNewUnit` depending on whether a unit or `NEWUNIT` specifier is present. It threads connection specs, queries `GetNewUnit` after spec processing for `NEWUNIT`, and then ends the statement.

`genDataTransferStmt` drives `READ`, `WRITE`, and `PRINT`. It classifies the statement as formatted, list, namelist, internal, and descriptor-backed internal IO; selects the correct `Begin...` runtime entry; builds begin-call arguments including format strings/descriptors or internal buffers; emits condition handlers and control specifier calls; lowers the item list or namelist call; handles deferred `SIZE` and asynchronous `ID` outputs; and finally ends the IO statement.

Item-list lowering dispatches by item type. `genOutputItemList` picks scalar, character, complex, descriptor, or derived-type output runtime calls. `genInputItemList` handles variables, vector subscripts, descriptors, logical post-conversion, and implied-do loops. `genIoLoop` emits either `fir.do_loop` when no runtime result checks are needed or `fir.iterate_while` when transfers must stop after an IO condition. `makeNextConditionalOn` wraps later calls in nested `fir.if` operations when prior calls returned failure.

`genInquireStatement` has three paths: inquire by unit, inquire by file name, or `IOLENGTH`. Unit/file inquiries begin an inquire runtime statement, thread character/integer/logical result specs, then end. `IOLENGTH` lowers an output item list in unformatted mode, calls `GetIoLength`, stores the result, and ends.

## Dependencies

This file depends heavily on `AbstractConverter`, `FirOpBuilder`, FIR dialect operations, MLIR control-flow operations, Flang parser node types, semantic expression and symbol utilities, runtime IO declarations from `flang/Runtime/io-api.h`, runtime builders from `RTBuilder.h`, namelist and defined-IO semantics helpers, character/complex builder helpers, vector subscript lowering, and location-to-file/line support.

## Integration Points

- The bridge/lowering pipeline calls the public `Fortran::lower::gen...Statement` entry points for corresponding parser statements.
- Runtime calls are declared or fetched through `fir::runtime::getIORuntimeFunc`, so signatures must match `runtime/io-api.h` and runtime type builders.
- Name generation uses `converter.mangleName` and `fir::NameUniquer` conventions for namelist groups, generated tables, and descriptors.
- Expression lowering flows through `converter.genExprValue`, `genExprAddr`, and `genExprBox`; statement contexts own temporary lifetime.
- Data transfer and namelist IO integrate with semantics for defined IO, symbols, common blocks, allocatable/pointer tests, and derived-type metadata.
- Result `mlir::Value`s returned from many statement generators represent `IOSTAT`-style values for caller-side branch handling on `ERR`, `END`, or `EOR`.

## Risks

- Runtime ABI drift is high risk: the file hardcodes runtime key selection and positional arguments for many IO APIs.
- Several paths are explicitly unsupported or fatal, including defined IO procedure pointers, character descriptors to contiguous buffers, nonstandard assigned-format cases, and some runtime specifiers such as `DISPOSE`.
- Nested conditional generation for checked IO calls can create branch-heavy IR, especially in large item lists and implied-do loops.
- Unit-number overflow handling splits control flow and requires `StatementContext` scope finalization through `bigUnitIfOp`; mistakes can leak temporaries or store wrong `IOSTAT` values.
- Namelist and defined-IO metadata may be static or local depending on symbol properties. Incorrect locality classification can produce invalid global initializers or stale procedure addresses.
- Logical input and inquiry values are passed as runtime `bool` storage and then widened back; representation assumptions are intentionally minimized but still sensitive.

## Test/Build Signals

- Build coverage should compile this file as part of Flang lowering with FIR, MLIR control-flow, and runtime builder headers.
- Useful tests are FIR/HLFIR lowering checks for `OPEN`, `CLOSE`, positioning statements, `READ`/`WRITE`/`PRINT`, internal IO, namelist IO, `INQUIRE`, `IOLENGTH`, implied-do IO loops, vector-subscript input, derived-type defined IO, `IOSTAT`/`IOMSG`/`ERR`/`END`/`EOR`, `NEWUNIT`, asynchronous `ID`, and oversized unit numbers.
- Runtime ABI tests should verify generated call names and argument ordering against `runtime/io-api.h`.
- Negative or TODO-facing tests should cover unsupported specifiers and character/assigned-format edge cases without silently generating invalid IR.
