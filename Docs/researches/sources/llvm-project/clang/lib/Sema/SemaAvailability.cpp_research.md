# Research: sources/llvm-project/clang/lib/Sema/SemaAvailability.cpp

Source group: `group-004964-6f0e39f4ac0e`
Grouped report: `Docs/researches/groups/group-004964-6f0e39f4ac0e_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaAvailability.cpp`
Purpose: diagnose uses of deprecated, unavailable, and partially available declarations, including delayed diagnostics, Objective-C-specific behavior, and unguarded-availability analysis for `@available` / `__builtin_available`.

Important symbols/configuration:
- `getAttrForPlatform` selects the best `AvailabilityAttr` for the current target platform/environment, respecting inferred effective attrs and app-extension platform spelling.
- `Sema::ShouldDiagnoseAvailabilityOfDecl` computes effective availability, following typedef underlying types, ObjC interface definitions, enum constants to enums, and `+new` to `-init`.
- `ShouldDiagnoseAvailabilityInContext` suppresses diagnostics when the enclosing declaration context is equally/more restricted, with special handling for HLSL, ObjC implementations, and macro-generated Foundation enum typedef patterns.
- `DoEmitAvailabilityWarning` is the main emitter for deprecated/unavailable/not-yet-introduced diagnostics, messages, fix-its, and notes.
- `DiagnoseUnguardedAvailability` is a recursive AST visitor that tracks nested `if (@available(...))` / `if (__builtin_available(...))` guards via `AvailabilityStack` and warns on unguarded uses.
- Helper pieces: `createAttributeInsertion`, `tryParseObjCMethodName`, `findEnclosingDeclToAnnotate`, `StmtUSEFinder`, `LastDeclUSEFinder`, and `extractAvailabilityExpr`.

Dependencies:
- Relies on `AvailabilityAttr`, `DeprecatedAttr`, `UnavailableAttr`, target triple/environment info, Objective-C AST nodes, delayed diagnostics, and `FunctionScopeInfo`.
- Uses `Preprocessor` macro queries to offer `API_AVAILABLE(...)` fix-its when possible.
- Traversal code depends on `DynamicRecursiveASTVisitor`.

Integration role:
- Central availability-diagnostics policy for declaration references across C++, C, Objective-C, and HLSL.
- Integrates target deployment version, platform environment, enclosing-decl availability, and control-flow guards into a unified warning/error pipeline.
- Supports both immediate reference checks and deferred function-body analysis for partial availability.

Risks:
- Behavior is highly target-specific, especially Apple platform/environment and HLSL rules.
- Availability context suppression is subtle; wrong suppression can either spam diagnostics or miss real deployment issues.
- Fix-it generation depends on source shapes, macro availability, and statement-range heuristics; it is useful but fragile.
- The unguarded-availability analysis is flow-structure-aware only for explicit availability `if` patterns, not arbitrary control/data flow.

Study notes:
- Read in two passes: first the direct diagnosis path (`ShouldDiagnoseAvailabilityOfDecl` + `DoEmitAvailabilityWarning`), then the AST visitor for unguarded availability.
- The distinction between `ReferringDecl` and `OffendingDecl` matters: diagnostics may point at a related decl carrying the effective attribute.
- ObjC support is deeply embedded; availability here is not just a generic attribute warning system.
