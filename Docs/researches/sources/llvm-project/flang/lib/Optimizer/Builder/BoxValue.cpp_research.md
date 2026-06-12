# Research: sources/llvm-project/flang/lib/Optimizer/Builder/BoxValue.cpp

## Purpose

This file implements utility operations and debug printers for FIR `ExtendedValue` and box-like value classes. It provides common accessors for bases, character lengths, type parameters, array-ness, substitution of base addresses, verifier helpers, and extent lookup.

## Important APIs/Data Structures

- `fir::getBase` extracts the underlying `mlir::Value` from any `ExtendedValue` variant.
- `fir::getLen` returns character length for character scalar/array boxes and fatal-errors for descriptor boxes that require runtime descriptor reads.
- `fir::substBase` clones an extended value with a replacement base address.
- `fir::getTypeParams` returns dynamic type parameters, currently character lengths for character boxes.
- `fir::isArray` identifies array-like extended values.
- Stream operators print `CharBoxValue`, `ArrayBoxValue`, `CharArrayBoxValue`, `ProcBoxValue`, `BoxValue`, `MutableBoxValue`, `PolymorphicValue`, and generic `ExtendedValue`.
- `MutableBoxValue::verify` and `BoxValue::verify` perform debug consistency checks.
- `fir::factory::getExtentAtDimension` fetches one extent from an extended value.

## Control Flow

Most functions dispatch through `ExtendedValue::match` on the active variant. Type-parameter logic first unwraps reference and sequence types and exits when the base type has no dynamic size. Printing functions stream each value's core address plus optional bounds, extents, and parameter vectors. Verifiers inspect FIR box/reference types, rank-sized vectors, and character parameter counts.

## Dependencies

The implementation depends on `BoxValue.h`, FIR builder utilities, FIR type helpers, MLIR builtin types, LLVM debug streams, and TODO diagnostics for unsupported descriptor type-parameter reads.

## Integration Points

These helpers are used throughout FIR builder and lowering code whenever a generic `ExtendedValue` must be converted into a base address, passed through a modified address, queried for shape/type parameters, or debug-printed. `getExtentAtDimension` integrates with factory shape helpers to support array element and slice construction.

## Risks

`getLen` and `getTypeParams` intentionally fatal/TODO for descriptor-backed values when descriptor reads are required. Callers must not assume every extended value exposes compile-time or side-channel length data. `substBase` depends on each box variant's `clone` preserving the right metadata. Verifiers are debug aids and are not guaranteed to run, so invariants must be maintained by constructors and callers.

## Test/Build Signals

Tests should cover lowering of character values, arrays with explicit bounds/extents, mutable boxes for allocatable/pointer variables, polymorphic boxes, and descriptor-backed character or dynamic type-parameter cases. Build signals come from `FIRBuilder` users and from compile-time variant coverage when `ExtendedValue` changes.
