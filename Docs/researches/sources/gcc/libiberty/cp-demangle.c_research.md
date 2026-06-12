# Research: sources/gcc/libiberty/cp-demangle.c

## Purpose
`cp-demangle.c` is the main GNU v3/Itanium ABI demangler implementation in `libiberty`. It parses mangled names into a tree of `demangle_component` nodes and then prints that tree back into human-readable C++ or Java-style output. It also provides ABI-facing entry points such as `__cxa_demangle` in runtime-library builds.

## Important APIs/Data Structures
- Public or externally visible entry points:
  - `cplus_demangle_v3`
  - `cplus_demangle_v3_callback`
  - `java_demangle_v3`
  - `java_demangle_v3_callback`
  - `__cxa_demangle`
  - `__gcclibcxx_demangle_callback`
  - `is_gnu_v3_mangled_ctor`
  - `is_gnu_v3_mangled_dtor`
  - component-construction/printing helpers such as `cplus_demangle_fill_name`, `cplus_demangle_fill_ctor`, `cplus_demangle_fill_dtor`, `cplus_demangle_print`, and `cplus_demangle_print_callback`.
- Core internal structures:
  - `struct d_info` parser state, shared through `cp-demangle.h`.
  - `struct d_standard_sub_info` for predefined substitution expansions.
  - `struct d_print_template`, `struct d_print_mod`, `struct d_growable_string`, `struct d_component_stack`, `struct d_saved_scope`, `struct d_info_checkpoint`, and `struct d_print_info`.
- Important macros and limits:
  - character helpers `IS_DIGIT`, `IS_UPPER`, `IS_LOWER`
  - subtree accessors `d_left`, `d_right`
  - recursion guards such as `MAX_RECURSION_COUNT` and `DEMANGLE_RECURSION_LIMIT`
  - compile-mode switches including `IN_LIBGCC2`, `IN_GLIBCPP_V3`, `STANDALONE_DEMANGLER`, `CP_DEMANGLE_DEBUG`, and `CHECK_DEMANGLER`.

## Control Flow
- Parsing starts with `d_demangle_callback`, which classifies the input as a mangled symbol, type, or special global constructor/destructor encoding, initializes `d_info`, allocates parser storage on the stack, and dispatches into `cplus_demangle_mangled_name` or `cplus_demangle_type`.
- `cplus_demangle_mangled_name` expects the `_Z` prefix, then delegates to `d_encoding`. `d_encoding` decides between special names and ordinary names, optionally parses function types and constraints, and wraps the result in a typed-name component when parameters are present.
- The parser then descends through many grammar-specific helpers such as `d_name`, `d_nested_name`, `d_operator_name`, `d_special_name`, `d_type`, `d_template_args`, `d_expression`, `d_local_name`, and `d_substitution`. These helpers build a `demangle_component` tree in the preallocated component array.
- Printing is separated from parsing. `cplus_demangle_print_callback` initializes `d_print_info`, pre-counts template/scope usage with `d_count_templates_scopes`, and recursively renders components into a buffered callback stream.
- String-returning APIs (`cplus_demangle_v3`, `java_demangle_v3`, `__cxa_demangle`) wrap the callback printer with `d_growable_string` and `d_growable_string_callback_adapter`, then return heap-backed results.
- Constructor/destructor probes reuse the same parser with reduced options in `is_ctor_or_dtor`, then walk the resulting component tree until they find `DEMANGLE_COMPONENT_CTOR` or `DEMANGLE_COMPONENT_DTOR`.

## Dependencies
- Includes `config.h` when available plus standard headers `stdio.h`, `stdlib.h`, `string.h`, `limits.h`, and optionally `alloca.h`.
- Depends on `ansidecl.h`, `libiberty.h`, `demangle.h`, and `cp-demangle.h`.
- Shares internal contracts with `cp-demint.c`, which uses declarations and tables exported from this file through `cp-demangle.h`.
- Interacts with the multi-style dispatcher in `cplus-dem.c`, which calls `cplus_demangle_v3` and `java_demangle_v3`.

## Integration Points
- Runtime-library builds replace the generic API names with ABI-required interfaces `__cxa_demangle` and `__gcclibcxx_demangle_callback`.
- External component-tree users can call fill/print helpers from this file together with `cplus_demangle_v3_components` from `cp-demint.c`.
- Java demangling is not a separate parser; it is the same parser with Java-specific print flags (`DMGL_JAVA`, `DMGL_RET_POSTFIX`).
- Build-time macros from `configure.ac` affect header inclusion, allocation strategy, debug checking, and symbol visibility.

## Risks
- This file is parser-heavy and recursion-heavy. Incorrect recursion-limit changes can turn malformed inputs into stack exhaustion or silent truncation.
- Parse correctness depends on tight coordination between grammar helpers, substitution bookkeeping, and printer logic. Small local edits can invalidate non-local assumptions.
- Several modes change symbol visibility and exported API shape (`IN_GLIBCPP_V3`, `IN_LIBGCC2`), so edits must preserve both libiberty and runtime-library builds.
- The component/printer pre-counting logic explicitly says it must mirror printing behavior. Divergence there can lead to printing failures or mis-sized temporary structures.

## Test/Build Signals
- Build signals include successful compilation under the different macro modes described in the file header, especially `IN_GLIBCPP_V3` and non-GLIBCPP libiberty mode.
- Functional signals include successful demangling of ordinary `_Z...` symbols, Java-style names, constructor/destructor detection, and callback-based demangling without heap allocation.
- Negative-path signals matter here: malformed names should return `NULL` or status `-2`, and allocation failures in `__cxa_demangle` should map to status `-1`.
- The file contains an optional `STANDALONE_DEMANGLER` main program and `CP_DEMANGLE_DEBUG` instrumentation, both of which are useful for manual parser validation builds.
