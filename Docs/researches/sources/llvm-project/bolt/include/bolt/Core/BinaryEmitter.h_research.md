# Research: sources/llvm-project/bolt/include/bolt/Core/BinaryEmitter.h

## Purpose
This header declares top-level emission helpers for writing BOLT code and data through LLVM MC streaming infrastructure.

## Important APIs/Data Structures
`emitBinaryContext(MCStreamer &, BinaryContext &, StringRef OrgSecPrefix = "")` emits all code and data represented by a `BinaryContext`. `emitFunctionBody(MCStreamer &, BinaryFunction &, FunctionFragment &, bool EmitCodeOnly)` emits one function fragment body, with the caller responsible for symbols and current section selection.

## Control Flow
The context-level emission function is used when BOLT is ready to materialize rewritten binary contents. It traverses context-owned functions, sections, and data, optionally renaming original sections through `OrgSecPrefix`. The function-body helper emits instructions/data for a specific `BinaryFunction` and `FunctionFragment`; callers set up section/symbol context first.

## Dependencies
The header depends on LLVM `StringRef` and forward declarations for `MCStreamer`, `BinaryContext`, `BinaryFunction`, and `FunctionFragment`. Implementations depend on the broader BOLT and LLVM MC emission machinery, but that is outside this header.

## Integration Points
`BinaryContext` creates streamers and owns the data being emitted. `BinaryFunction` and `FunctionLayout`/`FunctionFragment` provide the code layout. `AddressMap` and debug rewriting rely on emitted symbols and output addresses produced by this path.

## Risks
Emission is section-sensitive: `emitFunctionBody` explicitly requires callers to emit symbols and select the destination section. `OrgSecPrefix` must avoid name collisions while keeping downstream consumers able to identify original sections. `EmitCodeOnly` changes what is materialized, so callers must match it to the surrounding emission phase.

## Test/Build Signals
Build signals come from compiling emission users against these declarations. Runtime signals include successful object streaming, correct section names, emitted function sizes matching `BinaryContext::calculateEmittedSize`, valid relocations, and usable output address mappings.
