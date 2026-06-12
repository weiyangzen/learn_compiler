# Research: sources/llvm-project/flang/include/flang/Parser/tools.h

## Purpose

This header provides generic and targeted helper APIs for inspecting parse-tree nodes. It centralizes name extraction, wrapper unwrapping, source-range discovery, coindexed-object detection, and a few statement-specific queries.

## Important APIs/data structures

- `GetLastName` and `GetFirstName` overloads navigate common designator, declaration, and call forms to find the relevant `Name`.
- `UnwrapperHelper` recursively unwraps pointers, `common::Indirection`, variants, tuples, optionals, statements, wrappers, unions, and constraints.
- `Unwrap<T>`, `UnwrapRef<T>` provide typed access to a nested node when present.
- `HasSource`, `HasTypedExpr`, `HasTypedCall`, and `HasTypedAssignment` detect conventional parse-tree members.
- `GetSource` and `GetLastSource` recursively find the first or last `CharBlock` source in nested parse-tree containers.
- Additional helpers detect coindexed named objects, single-variable assignment RHS, data-ref designator names, statement labels, and final labels of blocks or directive constructs.

## Control flow

Most helpers are template-recursive. They inspect the current type at compile time using parse-tree traits, then descend through conventional fields (`thing`, `v`, `u`, `t`, `statement`) or standard containers until they find the requested type or source span. Non-template helpers encode domain-specific traversal paths for frequently queried Fortran constructs.

## Dependencies

The header depends directly on `parse-tree.h` and indirectly on the parse-tree class trait conventions declared there. It uses `common::visit`, `common::Indirection`, and `DEREF` idioms from Flang common utilities through the parse-tree dependency.

## Integration points

- Semantic checks use name and source helpers to diagnose user constructs.
- Unparsing and tooling can use `GetSource` to recover node spans.
- Loop, block, OpenMP, and OpenACC analysis can use final-label helpers.
- Consumers of parse-tree nodes depend on the trait conventions established in `parse-tree.h`.

## Risks

- Template recursion relies on consistent parse-tree member names and traits; new node shapes can become invisible to helpers.
- `UnwrapRef` dereferences without local error recovery and assumes the requested node exists.
- Source discovery returns optional spans and may miss nodes that lack `source` or standard wrapper traits.
- Overload-specific name helpers must be updated when new designator forms are added.

## Test/build signals

Build failures in semantic or parser tools often reveal trait drift. Focused tests should cover source lookup through variants, tuples, lists, optionals, indirections, statement wrappers, coindexed objects, final labels, and first/last name extraction for nested designators.
