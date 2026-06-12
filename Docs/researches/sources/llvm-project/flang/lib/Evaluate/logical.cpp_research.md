# Research: sources/llvm-project/flang/lib/Evaluate/logical.cpp

## Purpose

This file provides explicit template instantiations for Flang's logical value model. It ensures that the `value::Logical` template declared and defined through `flang/Evaluate/logical.h` is emitted for the supported storage widths used by the evaluator.

## Important APIs and Data Structures

- `Fortran::evaluate::value::Logical<BITS>` is the central template being instantiated.
- The instantiated widths are `8`, `16`, `32`, and `64`, corresponding to logical kinds that the evaluator can represent with those bit sizes.
- No local functions, helper classes, or runtime data structures are defined in this translation unit.

## Control Flow

There is no runtime control flow in this file. Compilation includes `flang/Evaluate/logical.h`, opens the `Fortran::evaluate::value` namespace, and explicitly instantiates `Logical<8>`, `Logical<16>`, `Logical<32>`, and `Logical<64>`.

## Dependencies

The only direct source dependency is `flang/Evaluate/logical.h`. All behavior, operators, representation details, and invariants for logical values live in that header or its transitive dependencies. This `.cpp` file depends on those template definitions being complete enough for explicit instantiation.

## Integration Points

The file integrates with the Evaluate library by centralizing object-code emission for common logical template specializations. Other parts of semantic folding and constant evaluation can use logical values of these widths without each translation unit independently emitting template code. It also acts as a build-level declaration of the logical widths supported by this part of the evaluator.

## Risks

The main risk is mismatch with kind support elsewhere. If target characteristics or type defaults add a logical kind that maps to a width not instantiated here, link failures or missing behavior can result. Conversely, removing an instantiation that is still referenced by constant folding or expression evaluation can break linking. Because all behavior is in the header, semantic bugs in logical operations will not be visible from this file alone.

## Test and Build Signals

Build signals are primarily linker and compiler signals: missing template definitions, duplicate instantiations, or unresolved references to `Logical<BITS>` methods. Behavioral tests should come from constant folding and semantic tests involving LOGICAL kinds 1, 2, 4, and 8 or their target-specific equivalents. This file itself has no independent execution path to unit test.
