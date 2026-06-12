# Research: sources/gcc/libgcobol/exceptl.h

## Purpose
`exceptl.h` defines the library-side metadata schema for exception classification. It supplements `ec.h` by describing which exceptions are treated as fatal, nonfatal, implementor-defined, or still unimplemented, and it declares the exported exception descriptor table used at runtime.

## Important APIs/data structures
- `static const ec_type_t simon_says_important[]` is a curated list of exception codes considered especially important by the runtime. It includes bounds, data, size, and program-call failures.
- `enum ec_disposition_t` classifies implemented and unimplemented exception behaviors:
  - `ec_category_none_e`
  - `ec_category_fatal_e`
  - `ec_category_nonfatal_e`
  - `ec_category_implementor_e`
  - `uc_category_*` variants, offset by `0x80`, for unimplemented categories
- `struct ec_descr_t` packages:
  - `type`
  - `disposition`
  - `name`
  - `description`
  - `operator==(ec_type_t)` for convenient matching
- Exported table API:
  - `ec_type_t ec_type_of(const cbl_name_t name);`
  - `extern ec_descr_t __gg__exception_table[];`
  - `extern ec_descr_t *__gg__exception_table_end;`

## Control flow
- The header itself only declares metadata, but it defines the lookup pattern used elsewhere:
  - a textual or symbolic exception name maps to `ec_type_t` through `ec_type_of`,
  - descriptor-table consumers inspect `disposition` and descriptions,
  - important exceptions can be recognized quickly through `simon_says_important`.
- The inventory comments document expected coverage gaps and anchor the meaning of `uc_category_*`.

## Dependencies
- Depends on types from `ec.h`, especially `ec_type_t`.
- Uses `cbl_name_t`, which comes from broader runtime/compiler name-type definitions outside this file’s body.
- Expects an implementation unit to define `__gg__exception_table`, `__gg__exception_table_end`, and `ec_type_of`.

## Integration points
- Runtime diagnostics and declarative exception handling can use the descriptor table to render human-readable names and choose severity.
- Compiler-generated references to named exceptions need `ec_type_of` and the stable enum namespace from `ec.h`.
- The “unimplemented” category mechanism provides a bridge between standards-complete exception naming and incomplete runtime support.

## Risks
- `simon_says_important` is hand-maintained and may fall out of sync with actual operational severity if new exceptions are added elsewhere.
- The `uc_category_*` encoding overloads the same enum with a high-bit convention, which is compact but not self-validating.
- Correctness depends on the external exception table matching these declarations exactly; the header alone cannot enforce table completeness.
- The comment inventory shows acknowledged gaps in standards coverage, so consumers must be prepared for partially implemented exception semantics.

## Test/build signals
- Build signal: users of `ec_descr_t`, `ec_type_of`, and the exported table compile only if shared exception/name types remain consistent.
- Runtime signal: exception name lookup and message rendering should be able to walk from `__gg__exception_table` to `__gg__exception_table_end`.
- Coverage signal: tests that raise listed important exceptions should confirm the expected disposition and human-readable description path.
- Negative signal: missing table entries would likely surface as lookup failures or default handling rather than compile-time errors.
