# Research: sources/llvm-project/clang/test/SemaObjCXX/Inputs/nullability-pragmas-1.h

Source group: `group-006086-cfdbd628d42e`
Grouped report: `Docs/researches/groups/group-006086-cfdbd628d42e_research.md`

## `sources/llvm-project/clang/test/SemaObjCXX/Inputs/nullability-pragmas-1.h`
Purpose: broad regression suite for `#pragma clang assume_nonnull` in ObjC/ObjC++, covering functions, typedefs, blocks, member pointers, properties, categories, bridged CF typedefs, ivars, and diagnostic quality. Important symbols include root classes `NSError` and `A`, pointer typedefs (`NSErrorPtr`, `CFErrorRefPtr`, `int_ptr`, `A_ptr`, `block_ptr`), category methods on `A`, and the inline `f30` conversions that prove inferred `_Nonnull` changes type checking. Dependencies: Objective-C runtime syntax, block syntax, bridge attributes, and pragma-based nullability defaults. Integration role: central semantics test for how assume-nonnull affects declarations, where it should not infer nullability through typedefs, and how diagnostics surface for nested pointers. Risks/study notes: many expectations hinge on exact inferred types in diagnostics; small changes in qualifier propagation, typedef sugar preservation, or block-pointer treatment will shift multiple notes/errors.
