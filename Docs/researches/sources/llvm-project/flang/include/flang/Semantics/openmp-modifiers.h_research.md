# Research: sources/llvm-project/flang/include/flang/Semantics/openmp-modifiers.h

## Purpose
Provides descriptor and validation utilities for OpenMP clause modifiers in Flang's parse tree. It encodes modifier properties, OpenMP-version availability, valid clauses, and reusable checks for required, unique, ultimate, and exclusive modifiers.

## Important APIs/Data Structures
`OmpProperty` defines `Required`, `Unique`, `Exclusive`, `Ultimate`, and `Post`; `OmpProperties` and `OmpClauses` are `EnumSet` wrappers. `OmpModifierDescriptor` stores a diagnostic name plus version-indexed property and clause maps. `OmpGetDescriptor<T>()` has explicit specializations for parser modifier types. Helper APIs include `OmpGetModifiers`, `OmpGetUniqueModifier`, `OmpGetRepeatableModifier`, `OmpGetModifierSource`, and `OmpVerifyModifiers`.

## Control Flow
`OmpVerifyModifiers` fetches the modifier list from a clause and runs five validators: version support, required presence, uniqueness, ultimate ordering, and exclusivity. Template helpers visit the modifier variant alternatives and emit diagnostics through `SemanticsContext`.

## Dependencies
Depends on parser OpenMP parse-tree classes, `SemanticsContext`, LLVM OpenMP clause IDs, `llvm::iterator_range`, and variant/list support.

## Integration Points
OpenMP clause semantic checks can call `OmpVerifyModifiers` after parsing a clause. Descriptor specializations connect parser-specific modifier node types to OpenMP specification rules.

## Risks
The template machinery assumes clause tuple layout and `Modifier::Variant` conventions. Adding parser modifiers without a descriptor specialization or without updating versioned maps can cause compile failures, unreachable paths, or incorrect diagnostics.

## Test/Build Signals
Compilation validates descriptor specialization coverage for referenced modifier types. Semantic tests should exercise illegal duplicates, missing required modifiers, old-version modifiers, exclusive combinations, and pre/post ultimate ordering.
