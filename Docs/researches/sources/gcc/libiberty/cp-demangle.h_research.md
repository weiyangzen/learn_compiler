# Research: sources/gcc/libiberty/cp-demangle.h

## Purpose
`cp-demangle.h` is the private shared header between `cp-demangle.c` and `cp-demint.c`. It defines the parser state and compact metadata types that both translation units need in order to build, inspect, and print GNU v3 demangler component trees.

## Important APIs/Data Structures
- `struct demangle_operator_info`: maps a mangled operator code to its printable name, printable length, and arity.
- `enum d_builtin_type_print`: describes how builtin literal values should be rendered, including integer, unsigned, long, bool, float, and void-specific formats.
- `struct demangle_builtin_type_info`: stores builtin type spelling, Java spelling, lengths, and print mode.
- `struct d_info`: the core parser-state object holding:
  - input span (`s`, `send`, `n`)
  - option bits
  - preallocated component and substitution arrays
  - `last_name`, `expansion`, expression/conversion flags, unresolved-name state, and recursion level.
- Parsing helper macros:
  - `d_peek_char`, `d_peek_next_char`, `d_advance`, `d_check_char`, `d_next_char`, `d_str`.
- Shared declarations:
  - `cplus_demangle_builtin_types`
  - `cplus_demangle_mangled_name`
  - `cplus_demangle_type`
  - `cplus_demangle_init_info`
  - `cplus_demangle_operators` when not building with `IN_GLIBCPP_V3`.

## Control Flow
- This header does not implement logic itself, but it defines the state transitions that parsing code relies on.
- The `d_*` macros advance through the input string and embody the invariants documented in comments: avoid peeking past `'\0'`, avoid oversized advances, and avoid `d_check_char(di, '\0')`.
- Under `CHECK_DEMANGLER`, some macros become inline functions that abort on out-of-bounds access, which turns this header into a debugging and contract-enforcement layer rather than a passive declaration file.
- Symbol visibility changes with `IN_GLIBCPP_V3`: tables and parser functions become `static` in that configuration and `extern` otherwise.

## Dependencies
- Depends on types declared in `demangle.h`, especially `struct demangle_component`.
- Uses `size_t`, so consumers must compile in contexts where that type is available through prior includes.
- Assumes only `cp-demangle.c` and `cp-demint.c` include it; the file comment explicitly forbids broader use.

## Integration Points
- `cp-demangle.c` provides the builtin-type table and parser entry points declared here.
- `cp-demint.c` consumes those declarations to implement component-tree helper APIs without pulling in the full parser implementation.
- Build flags chosen by `configure.ac` can enable `CHECK_DEMANGLER` or other compile modes that change how this header expands.

## Risks
- Because this header encodes parser invariants as macros, unsafe external inclusion or misuse can bypass intended bounds assumptions.
- The dual `static`/`extern` visibility model is brittle: changing declarations without considering both modes can create duplicate-symbol or missing-symbol failures.
- `struct d_info` is a shared ABI at the source level between two C files. Field reordering or semantic changes require coordinated updates in both translation units.

## Test/Build Signals
- A healthy build signal is that both `cp-demangle.c` and `cp-demint.c` compile cleanly with the same view of `struct d_info` and the shared declarations.
- `CHECK_DEMANGLER` builds are an especially strong signal because the inline guards can catch parser bound violations earlier.
- Any linker error around `cplus_demangle_builtin_types`, `cplus_demangle_mangled_name`, `cplus_demangle_type`, or `cplus_demangle_operators` is a direct integration signal that this header and its implementations have diverged.
