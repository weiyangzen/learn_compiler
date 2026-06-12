# Research: sources/gperf/src/output.cc

## Purpose
`output.cc` implements gperf's code generator. It takes the optimized keyword set and hash parameters and prints compilable C/C++ source that contains constants, optional helper routines, the hash function, keyword storage, lookup tables or switch trees, and the final recognizer function.

## Important APIs/data structures
- Global formatting state:
  - `register_scs`, `const_always`, `const_readonly_array`, `const_for_struct` adapt emitted syntax to target language and constness.
- Type-selection helpers:
  - `smallest_integral_type(int n)` and `smallest_integral_type(int min, int max)` choose compact emitted integer types.
- `Output::compute_min_max()` and `num_hash_values()`: derive table bounds from the sorted keyword list.
- Constants emitters:
  - abstract `Output_Constants`
  - concrete `Output_Defines` and `Output_Enum`
- Case-insensitive support emitters:
  - `output_upperlower_table`
  - `output_upperlower_strcmp`
  - `output_upperlower_strncmp`
  - `output_upperlower_memcmp`
- Comparison abstraction:
  - `Output_Compare`
  - `Output_Compare_Strcmp`
  - `Output_Compare_Strncmp`
  - `Output_Compare_Memcmp`
- Core generation methods:
  - `output_hash_function`
  - `output_keylength_table`
  - `output_string_pool`
  - `output_keyword_table`
  - `output_lookup_array`
  - `output_lookup_pools`
  - `output_lookup_tables`
  - `output_lookup_function_body`
  - `output_lookup_function`
  - `output`

## Control flow
`Output::output()` orchestrates the entire emission sequence:
1. `compute_min_max()` reads the already sorted keyword list to establish bounds.
2. It derives emitted syntax policy from the selected language and const options.
3. It prints a version banner, the original command line via `option.print_options()`, and optionally the computed `-k` positions.
4. If character-set assumptions matter, it emits a compile-time ISO-646 guard.
5. It splices user verbatim declarations and optional struct declarations into the output stream.
6. It emits include directives, constants, case-folding helpers, hash function, tables/pools, lookup function, and trailing user verbatim code.

Within that flow:
- `output_hash_function()` emits either a direct sum expression or a switch/fallthrough-based accumulator depending on key-position layout and length sensitivity.
- `output_keyword_table()` lays out the main wordlist, preserving `KeywordExt::_final_index` and handling duplicate chains contiguously.
- `output_lookup_array()` builds an indirection table only for non-switch mode, with a custom negative-value encoding for duplicate ranges.
- `output_lookup_function_body()` chooses between switch-based and lookup-array-based recognizers, then inlines the appropriate comparison strategy.
- `output_lookup_function()` wraps the body with the correct signature and optional local enum/table declarations.

## Dependencies
- Standard headers for formatting, assertions, and character inspection.
- `options.h` for the global `option` object and all codegen flags.
- `version.h` for `version_string`.
- `keyword-list.h`/`KeywordExt` transitively through `output.h`.
- `positions.h` iterators for generating hash expressions from selected key positions.

## Integration points
- Consumes `Search` output invariants documented in the constructor comment:
  - the keyword list is sorted by `_hash_value`,
  - duplicate-equivalent keywords are offloaded to `_duplicate_link`,
  - accidental unresolved collisions must not remain.
- Writes user-provided declarations/code blocks back into the generated source with `#line` directives tied to the input file name from `Options`.
- Encodes naming decisions from `Options`: hash function name, lookup function name, class name, table names, constants prefix, slot name, and string pool name.
- Generated duplicate handling relies on `_final_index` assignments matching the search-stage duplicate topology.

## Risks
- The file is dense with option cross-products; small changes can easily break only one rare mode such as `SWITCH + DUP + TYPE + SHAREDLIB`.
- Emitted code depends on subtle invariants around `_min_hash_value`, `_max_hash_value`, `_total_duplicates`, and whether blank table entries are allowed.
- Duplicate lookup encoding uses overloaded negative integers in `lookup[]`; mistakes there would surface as hard-to-debug runtime failures in generated code.
- Charset assumptions are only guarded for ISO-646-like execution sets; portability beyond that path is explicitly rejected.
- The generator prints directly to `stdout`, so partial output can occur before late failures.

## Test/build signals
- Build signals:
  - `USE_DOWNCASE_TABLE` and `HAVE_DYNAMIC_ARRAY` introduce compile-time feature branches.
  - Emitted fallthrough annotations are compiler/version-sensitive and should be compiled under multiple language modes.
- Strong regression-test matrix implied by this file:
  - `strcmp` vs `strncmp` vs `memcmp` comparison generation.
  - `SWITCH` vs lookup table output.
  - `DUP` on/off.
  - `TYPE` on/off.
  - `SHAREDLIB` on/off.
  - `ENUM`, `GLOBAL`, `CONST`, `NULLSTRINGS`, `UPPERLOWER`, and different target languages.
- Generated-code tests should compile and execute the produced source, because most logic here is string-emission logic rather than directly executable library code.
