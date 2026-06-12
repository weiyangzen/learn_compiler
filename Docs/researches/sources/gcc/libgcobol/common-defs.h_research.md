# Research: sources/gcc/libgcobol/common-defs.h

## Purpose

`common-defs.h` is a foundational shared header for `libgcobol` and related COBOL compiler/runtime code. It centralizes numeric-storage constants, field and file enums, bitmask attributes, exception/declarative helper types, and small utility functions that multiple runtime and compiler translation units depend on.

## Important APIs/Data Structures

- Global compile-time constants and macros:
  `COUNT_OF`, `MAX_FIXED_POINT_DIGITS`, `MAXIMUM_TABLE_DIMENSIONS`, numeric display sign bits, reference flags, `MINIMUM_ALLOCATION_SIZE`, and `PTRCAST`.
- Core enums modeling COBOL semantics:
  `cbl_field_type_t`, `cbl_field_attr_t`, `cbl_figconst_t`, `cbl_file_org_t`, `cbl_file_access_t`, `cbl_file_mode_t`, `cbl_round_t`, `relop_t`, `logop_t`, `setop_t`, `bitop_t`, `file_stmt_t`, `file_close_how_t`, `cbl_compute_error_code_t`, `cbl_arith_format_t`, `cbl_truncation_mode`, `cbl_inspect_bound_t`, `special_name_t`, `classify_t`, `module_type_t`, and `convert_type_t`.
- Exception/declarative support:
  `ec_cmp`, `cbl_enabled_exception_t`, `cbl_declarative_t`, `cbl_enabled_exceptions_t`, and the template helper `enabled_exception_match`.
- Small stringification helpers:
  `classify_str()` and `cbl_file_mode_str()`.

## Control Flow

- Most of the file is declarative, but a few inline helpers encode active logic.
- `ec_cmp()` implements the match semantics between a raised exception code and a broader enabled exception class, including level-1/level-2 wildcard matching behavior.
- `cbl_declarative_t` constructors normalize internal state and copy bounded file lists; its ordering operator enforces precedence of file-name declaratives before mode declaratives before general declaratives.
- `cbl_enabled_exceptions_t::apply()` toggles membership in the underlying `std::set`, replacing existing entries when turning one on.
- `enabled_exception_match()` first searches for an exact `(ec,file)` match, then falls back to a file-agnostic exception entry using `ec_cmp`.

## Dependencies

- Includes the standard containers and algorithms used by the helper types: `list`, `set`, `vector`, and `algorithm`.
- Depends on `encodings.h` for `cbl_encoding_t`-adjacent type visibility and on `ec_type_t` definitions that are expected elsewhere in the shared include graph.
- Many declarations are intentionally shared across the compiler, runtime, and even external debugger support, as the comment notes for the duplicated `field_type` enum.

## Integration Points

- `charmaps.h` consumes numeric display sign constants from this file.
- Runtime arithmetic, file I/O, parser symbol handling, and declarative/exception control flow all rely on the enums and bitmasks defined here.
- The comment about the COBOL-aware GDB duplication makes this file an external interface boundary as well as an internal one.
- Because many other files include it, this header effectively defines a common vocabulary for field representation and runtime metadata across the subsystem.

## Risks

- The header is a high-blast-radius dependency: enum reordering, bitmask changes, or macro edits can silently break serialization, comparisons, debugger tooling, or parser/runtime coordination.
- Several comments explicitly warn about coupled data elsewhere, such as `valid_move()` matrices and GDB copies of `cbl_field_type_t`.
- Inline logic like `ec_cmp()` and declarative ordering is subtle domain behavior; changes here can alter exception handling semantics without any local compile failure.
- There is at least one suspicious implementation detail: `cbl_declarative_t::match_file()` uses a `static` cached `pend` pointer derived from instance state, which is easy to misread and may be fragile if expectations about object-local bounds change.

## Test/Build Signals

- Build health depends on widespread successful inclusion of this header across runtime and compiler translation units.
- Regression signals should include arithmetic tests, file declarative ordering tests, exception enable/match tests, and any debugger/tooling compatibility checks tied to duplicated enums.
- The file contains no standalone tests; verification is entirely through broad integration coverage.
