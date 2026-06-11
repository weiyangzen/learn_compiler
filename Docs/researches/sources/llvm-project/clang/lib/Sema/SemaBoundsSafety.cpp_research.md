# Research: sources/llvm-project/clang/lib/Sema/SemaBoundsSafety.cpp

Source group: `group-004965-1d841b651c4a`
Grouped report: `Docs/researches/groups/group-004965-1d841b651c4a_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaBoundsSafety.cpp`

Purpose: semantic checks for bounds-safety count attributes, especially `__counted_by`, `__counted_by_or_null`, `__sized_by`, and related field / pointer usage rules. The file validates both attribute placement on fields and later use sites where incomplete pointee types make bounds computation impossible.

Important symbols:
- `getCountAttrKind` maps `(CountInBytes, OrNull)` into `CountAttributedType::DynamicCountPointerKind`.
- `CheckCountedByAttrOnField` is the main declaration-time validator. It rejects unions, non-pointer/non-FAM fields, non-flexible arrays, bad pointee categories, and non-integer / non-field count expressions.
- `GetEnclosingNamedOrTopAnonRecord` and same-struct checks handle anonymous/unnamed record nesting when validating the count field reference.
- `GetCountedByAttrOnIncompletePointee` detects `counted_by` pointer types whose pointee remains incomplete.
- `CheckAssignmentToCountAttrPtrWithIncompletePointeeTy`, `BoundsSafetyCheckAssignmentToCountAttrPtr`, `BoundsSafetyCheckInitialization`, and `BoundsSafetyCheckUseOfCountAttrPtr` enforce the “incomplete pointee is only tolerated until actual use/assignment” policy.
- `EmitIncompleteCountedByPointeeNotes` centralizes follow-up diagnostics, including “complete the type” and “consider `sized_by`” guidance.

Dependencies and integration:
- Deeply tied to Clang AST/Sema entities: `FieldDecl`, `CountAttributedType`, `InitializedEntity`, `AssignmentAction`, `Decl::isFlexibleArrayMemberLike`, and `LangOptions::BoundsSafety`.
- Uses diagnostic IDs extensively; behavior is partly policy-driven by language options (`BoundsSafety`, strict flex array level).
- Integrates into general Sema assignment / initialization / expression-use paths through the `BoundsSafetyCheck*` entry points.

Risks / edge cases:
- Incomplete pointee handling is intentionally split-phase: some declarations are accepted but later uses error. That policy is subtle and easy to regress.
- `void * __counted_by(...)` is specially allowed as GNU-like byte-sized behavior; downstream code must preserve that distinction.
- The Linux-kernel workaround downgrades one invalid flexible-array case to warning when bounds safety is off, so behavior depends on frontend mode.
- Attribute source-range recovery is approximate for fixup notes; the TODO around precise `TypeLoc` means diagnostics may point near, not exactly at, the attribute spelling.

Study notes:
- Read this as two layers: declaration validation (`CheckCountedByAttrOnField`) and use-time enforcement for incomplete pointees.
- The invalid pointee classification enum is the core of diagnostic selection.
- Same-record validation carefully treats anonymous structs/unions as a semantic nesting problem, not just lexical equality.
