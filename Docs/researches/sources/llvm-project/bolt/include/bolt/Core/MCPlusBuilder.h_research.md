# Research: sources/llvm-project/bolt/include/bolt/Core/MCPlusBuilder.h

## Purpose
`MCPlusBuilder.h` declares BOLT's central target abstraction for creating, analyzing, matching, annotating, and transforming `MCInst` instructions. It provides generic annotation machinery and a large virtual interface implemented by X86, AArch64, and RISC-V builders.

## Important APIs and Data Structures
The file defines `IndirectBranchType` and `BTIKind`. `MCPlusBuilder` owns target analysis pointers (`MCInstrAnalysis`, `MCInstrInfo`, `MCRegisterInfo`, `MCSubtargetInfo`), annotation allocators, annotation-name maps protected by `RWMutex`, register alias maps, and register size maps.

Important generic APIs include operand ranges (`defOperands`, `useOperands`), annotation methods (`addAnnotation`, `getOrCreateAnnotationAs`, `tryGetAnnotationAs`, `removeAnnotation`, `stripAnnotations`, first-class EH/jump-table/tail-call/offset/label/size/dynamic-branch/RA-state helpers), equality over instructions/operands/expressions, alias and register-use queries, and `InstructionIterator`, which abstracts vector, array, pointer, and map-backed instruction iteration.

The virtual surface covers branch classification and creation, stack access, register semantics, relocation creation, indirect-branch and PLT analysis, pointer authentication, BTI fixups, veneers, tail calls, instruction shortening, conditional moves, inlining snippets, instrumentation snippets, and target-specific code generation.

## Control Flow
Construction initializes the default annotation allocator and target register alias/size maps. Generic code first asks target-independent helpers where possible, then dispatches to virtual target implementations for architecture-specific semantics. Annotation values are encoded in 56-bit immediate payloads plus an 8-bit annotation index, with generic annotations storing arena-allocated typed objects. Pattern matching can walk backward through an instruction window through `MCInstMatcher`.

## Dependencies
The header depends on BOLT `MCPlus` and `Relocation`, many LLVM MC classes, target opcodes, `BitVector`, `StringMap`, `RWMutex`, allocators, and standard containers. It forward-declares core BOLT CFG types.

## Integration Points
Almost every BOLT pass that inspects or modifies machine instructions depends on this interface. `BinaryContext` owns a target builder, pass headers use it for transformations, relocation handling uses `createRelocation` and expression extraction, jump-table analysis uses indirect-branch APIs, and emission relies on annotations being lowered or stripped correctly.

## Risks
This header is intentionally broad; unimplemented virtual methods call `llvm_unreachable`, so callers must gate use by target capability. Annotation immediate encoding rejects out-of-range values and stores pointers in immediates, so pointer width and lifetime assumptions matter. Generic annotation name creation is thread-safe, but annotation allocation requires unique allocators for parallel writers. Register alias maps and instruction-size maps must be initialized consistently with LLVM target data.

## Test and Build Signals
Signals include target-specific BOLT test suites, branch analysis, jump-table, relocation, instrumentation, BTI/pointer-auth, EH annotation, and instruction-emission tests. Build failures frequently indicate LLVM MC API changes or missing target overrides. Runtime failures often appear as `llvm_unreachable("not implemented")`, invalid annotation assertions, or incorrect CFG reconstruction.
