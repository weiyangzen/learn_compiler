# Research: sources/gcc/libgcobol/ec.h

## Purpose
`ec.h` defines the runtime/compiler shared exception-code namespace for COBOL exception conditions. It also exposes the mutable global exception state and the helper used to raise a new exception code from either generated code or runtime library code.

## Important APIs/data structures
- `enum ec_type_t` is the central taxonomy. Categories are encoded in high-byte-aligned ranges such as `ec_argument_e`, `ec_io_e`, `ec_program_e`, `ec_size_e`, and `ec_validate_e`, with specific subconditions following each base value.
- `EC_ALL_E` / `ec_all_e` reserve an all-categories mask-style value.
- `struct cblc_declarative_t` carries declarative metadata shared between compiler output and runtime handling.
- Global exception state:
  - `__gg__exception_code`
  - `__gg__exception_line_number`
  - `__gg__exception_file_status`
  - file/program/statement/source/section/paragraph name pointers
- `extern "C" void __gg__set_exception_code(ec_type_t ec, int from_raise_statement=0);`
- `exception_raise(ec_type_t)` is the inline convenience wrapper.

## Control flow
- The file itself is declarative, but it establishes the control path for exception raising:
  - runtime or generated code chooses an `ec_type_t`,
  - calls `exception_raise()` or `__gg__set_exception_code()`,
  - the implementation updates the exported global exception state,
  - declarative/diagnostic consumers can inspect the globals afterward.
- The comments also map file-status leading digits to standardized I/O exception families, which informs how I/O code translates status words into `EC-I-O-*` conditions.

## Dependencies
- Depends only on `<set>` at the header level, though this excerpt does not itself use a set type.
- Shared with both the GCC COBOL front end and `libgcobol`, so it is part of a cross-component ABI and semantic contract.
- `exceptl.h` builds directly on `ec_type_t` to classify and describe exceptions.

## Integration points
- `gfileio.cc` and other runtime files use this namespace indirectly when mapping status and error conditions into COBOL exceptions.
- Compiler-generated code can emit `ec_type_t` values and expect the runtime to understand them identically.
- Declarative exception handling, diagnostics, and debugger support all depend on the exported global state names and meanings remaining stable.

## Risks
- Enum ordering matters because subcodes are implicitly incremented from base category values; inserting new members in the middle can silently renumber later codes.
- The header mixes category-like values and specific conditions in one enum, which is compact but makes bitmask interpretation only partially regular.
- The shared global exception state is process-global rather than thread-local, which is a potential concurrency limitation.
- Comments describe intended I/O status mappings, but the actual correctness depends on implementations elsewhere staying synchronized with this contract.

## Test/build signals
- Build signal: both front-end and runtime translation units must compile against the same header without enum/layout mismatches.
- Runtime signal: raising an exception should update the exported globals consistently enough for declaratives and diagnostics to observe.
- Integration signal: file I/O operations that set status codes should result in coherent `EC-I-O-*` exception behavior.
- Negative signal: any renumbering or ABI drift would likely appear as misclassified runtime exceptions rather than compile errors.
