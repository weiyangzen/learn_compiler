# Research: sources/gcc/libstdc++-v3/config/abi/post/x86_64-linux-gnu/x32/baseline_symbols.txt

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_419c1ea91e22_0001: lines 1-3513
- chunk_bd4f9f51559e_0002: lines 3514-6162

## Synthesized Findings

### chunk_419c1ea91e22_0001 lines 1-3513

# Chunk Research: chunk_419c1ea91e22_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/x86_64-linux-gnu/x32/baseline_symbols.txt`
Line range: 1-3513

## Scope

This chunk is the first 3,513 lines of the x86_64 GNU/Linux x32 libstdc++ ABI baseline symbol list. It is data, not executable source: every visible line is a `FUNC:` record containing one exported mangled C++ symbol and its symbol-version binding.

The baseline file has 6,162 total lines, so this chunk covers the first half of the function-symbol contract. It begins with C++20 module initializer symbols for `std` and `std.compat`, proceeds through CXXABI and libstdc++ function exports, and ends in the middle of the `std::__cxx11::basic_string<wchar_t>` member-function export group.

## APIs And Symbol Families

- Symbol record format: `FUNC:<mangled-name>@@<default-version>` for default exported definitions, with some compatibility aliases using single-`@` non-default version syntax.
- All 3,513 records in this chunk are function exports. No `OBJECT`, TLS, typeinfo object, vtable object, or size metadata lines appear in this range.
- Version namespaces visible here include `GLIBCXX_3.4` through `GLIBCXX_3.4.35` and `CXXABI_1.3` through `CXXABI_1.3.17`.
- The largest version cohorts in this chunk are `GLIBCXX_3.4` with 1,610 entries, `GLIBCXX_3.4.21` with 919 entries, `GLIBCXX_3.4.26` with 368 entries, `GLIBCXX_3.4.22` with 69 entries, and `GLIBCXX_3.4.35` with 53 entries.
- CXXABI exports cover typeinfo implementation classes and exception runtime helpers, including `__cxxabiv1::__class_type_info`, `__si_class_type_info`, `__vmi_class_type_info`, pointer/typeinfo catch and upcast helpers, exception-pointer APIs, and `bad_array_new_length`/related `what()` methods.
- libstdc++ exports include exception classes, debug-mode safe iterators, GNU extension internals, allocator and string APIs, iostreams, locale facets, filesystem, chrono timezone database hooks, random-device internals, system-error categories, and legacy strstream support.
- Both old ABI string symbols such as `std::basic_string`/`std::string` aliases and new ABI `std::__cxx11::*` symbols are present. This chunk contains many `char` and `wchar_t` overload sets.

## Control Flow

There is no direct control flow in this text file. Its operational role is in ABI validation:

- libstdc++ ABI-checking tools compare the symbols emitted by a built `libstdc++.so`/`libsupc++.so` for the x32 target against this baseline.
- Each line acts as a required function-level export contract. A missing line indicates a possible removed or hidden ABI symbol; an unexpected new line can indicate an ABI addition that needs version-map and baseline review.
- The order is lexical/by generated baseline output, not runtime dispatch order. Control flow between functions is not represented here.
- Runtime behavior is only inferable from symbol names. For example, exported `time_get`, `money_get`, `num_put`, filesystem, streambuf, and string members correspond to library code elsewhere, but this file does not encode their implementations.

## State And Data Effects

- The file records exported ABI state for one target variant: `x86_64-linux-gnu/x32`, where pointer-sized parameters in mangled names commonly appear as unsigned `j`/32-bit-sized ABI spellings rather than the LP64 forms used by the non-x32 baseline.
- It does not mutate runtime state. Its effect is build/test metadata: changing a line changes what the ABI checker accepts for this target.
- Symbol-version state is central. The same logical API can appear under old and newer version nodes, and some records intentionally preserve compatibility aliases, such as old `GLIBCXX_3.4` entries beside later default `GLIBCXX_3.4.5` or `GLIBCXX_3.4.21` variants.
- The chunk includes newly versioned `GLIBCXX_3.4.35` exports for module initializers, debug safe-iterator const overloads, string `starts_with`/`ends_with`, default-construction-constrained string constructors, and related recent ABI additions.
- Because this is a baseline, deletion, demotion from `@@` to `@`, spelling changes in mangled names, or movement to a different version node are externally visible ABI changes.

## Dependencies

- The content depends on the libstdc++ symbol version scripts, target configuration, compiler ABI mangling, enabled library features, and the generated export set from the x32 build.
- It corresponds to symbols implemented across libstdc++ and libsupc++ sources, including exception handling, RTTI, debug mode, locale, filesystem, chrono, iostream, string, allocator, and GNU extension implementation files.
- The CXXABI entries depend on the Itanium C++ ABI naming and libsupc++ runtime contracts.
- ABI-check generation depends on tooling outside this chunk, typically `nm`/`readelf`-style symbol extraction plus libstdc++ scripts that normalize emitted symbols into `baseline_symbols.txt`.
- The chunk is target-specific. It should not be assumed interchangeable with x86_64 LP64, i386, or other architecture baselines.

## Notable Symbol Groups

- Lines 1-2: C++ module initializer exports for `std` and `std.compat`, versioned at `GLIBCXX_3.4.35`.
- Lines 3-71: transaction-safe clone exports for standard exception constructors, destructors, and `what()` functions, mostly versioned at `GLIBCXX_3.4.22` with CXXABI exception entries.
- Lines 72-101 and 182-198: core `__cxxabiv1` RTTI class destructors and catch/upcast/dynamic-cast helpers.
- Lines 107-214: debug-mode iterator and safe-container support, including new const-qualified `GLIBCXX_3.4.35` safe-sequence operations.
- Lines 215-367: old-ABI `std::basic_string<char/wchar_t>` const access/search/comparison APIs, including `starts_with` and `ends_with` additions at `GLIBCXX_3.4.35`.
- Lines 370-426 and around 1974-2019: `std::filesystem` and `std::filesystem::__cxx11` path, directory iterator, error, and operation exports at `GLIBCXX_3.4.26`.
- Lines 428-1320: locale and facet APIs, including `moneypunct`, `numpunct`, `messages`, `time_get`, `money_get`, `money_put`, `codecvt`, `collate`, `num_get`, and `num_put`, with both old and `std::__cxx11` ABI forms.
- Lines 1366-1947: old-ABI `std::basic_string<wchar_t>` and `std::string` mutation, construction, replacement, reserve, and concatenation exports.
- Lines 2020-3075: stream and file-buffer exports, including `basic_filebuf`, `basic_fstream`, `basic_ios`, `basic_iostream`, `basic_istream`, `basic_ostream`, `basic_streambuf`, `basic_stringbuf`, string streams, and legacy strstreams.
- Lines 3117-3513: new-ABI `std::__cxx11` locale and `basic_string` exports; the chunk ends while still inside the `std::__cxx11::basic_string<wchar_t>` overload set.

## Risks And Invariants

- Baseline churn is high risk. A changed mangled spelling can represent a true ABI break, a target ABI mismatch, or an accidental generation/configuration difference.
- The `@@` default-version marker is semantically important. Replacing it with single `@`, or vice versa, changes default symbol binding expectations.
- Compatibility aliases are intentional. Duplicate-looking APIs with different version nodes should not be deduplicated without checking the version map and ABI history.
- The x32 ABI uses target-specific type sizes in mangled names. Regenerating this file with an LP64 compiler or wrong multilib would produce systematically different symbols.
- The file is sorted/generated data. Manual edits can mask ABI regressions or create false-positive ABI failures in later checks.
- Newer groups such as `GLIBCXX_3.4.35` must stay consistent with the corresponding version script entries and with neighboring architecture baselines that intentionally support the same exports.

## Unresolved Cross-Chunk References

- The chunk ends at line 3513 in the middle of the `std::__cxx11::basic_string<wchar_t>` `replace` overload group. Lines after this chunk continue with additional `replace`, `reserve`, `_M_*`, construction, assignment, and other new-ABI string exports.
- Object exports, vtables, typeinfo objects, and any later function families in the full baseline are outside this range.
- The version script definitions that assign these symbols to `GLIBCXX_*` and `CXXABI_*` nodes are outside this file.
- Implementations of all referenced functions are outside the chunk; this report only infers API families from mangled/demangled symbol names.
- The generation command and comparison harness for updating or validating this baseline are not visible in this range.


### chunk_bd4f9f51559e_0002 lines 3514-6162

# Chunk Research: chunk_bd4f9f51559e_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/x86_64-linux-gnu/x32/baseline_symbols.txt`
Line range: 3514-6162

## Overview

This chunk is the final 2,649-line segment of the x86_64-linux-gnu x32 libstdc++ ABI baseline symbol list. It is not executable implementation code; it is a generated ABI contract inventory. Each row records an exported dynamic symbol, its kind (`FUNC`, `OBJECT`, or `TLS`), an object size when applicable, the mangled symbol name, and the symbol version node after `@@`.

The chunk contains 1,133 function exports, 1,514 object exports, and 2 thread-local storage exports. The dominant versions are `GLIBCXX_3.4` and `GLIBCXX_3.4.21`, with additional ABI additions through `GLIBCXX_3.4.35` and C++ ABI versions through `CXXABI_1.3.15`, plus `CXXABI_FLOAT128`.

## APIs And Symbol Families

- `std::__cxx11::basic_string<wchar_t>`: the chunk opens in the middle of the wide-string C++11 ABI family. It includes `replace`, `reserve`, `pop_back`, `_M_append`, `_M_assign`, `_M_create`, `_M_length`, `_M_mutate`, `_S_assign`, `push_back`, constructors, destructors, assignment operators, `operator[]`, and `operator+=`. Most entries are `GLIBCXX_3.4.21`, with later default-construction symbols at `GLIBCXX_3.4.35` and `string_view` wrapper constructors at `GLIBCXX_3.4.26`.
- C++11 locale facets: constructors, destructors, facet ids, guard variables, typeinfo, and vtables for `std::__cxx11::collate`, `messages`, `numpunct`, `moneypunct`, `time_get`, `money_get`, `money_put`, and their `*_byname` variants for `char` and `wchar_t`.
- C++11 string stream family: exported operations for `std::__cxx11::basic_stringbuf`, `basic_stringstream`, `basic_istringstream`, and `basic_ostringstream`, including `str`, `swap`, `setbuf`, `seekoff`, `seekpos`, `overflow`, `pbackfail`, `underflow`, move constructors, allocator-aware constructors, destructors, and move assignment. Newer rvalue/allocator overloads appear at `GLIBCXX_3.4.29`; default constructors appear at `GLIBCXX_3.4.26`.
- Classic `std` locale and stream APIs: `std::codecvt`, `collate`, `num_get`, `num_put`, `time_get`, `time_put`, `money_get`, `money_put`, `moneypunct`, `messages`, `numpunct`, `locale`, `ctype`, `ios_base`, `basic_streambuf`, file/string/iostream vtables, and legacy `strstream` symbols.
- C++17/C++20/C++23 support exports: `std::from_chars`/`to_chars` for `_Float128`, float16, and bfloat16 helper symbols; `std::__format` formatting/encoding helpers; `std::__detail` atomic wait/notify helper exports; `std::__syncbuf_get_mutex`; and `std::ios_base_library_init`.
- C++ ABI/runtime exports: aligned `operator new`/`delete`, exception handling helpers such as `__cxa_call_terminate` and `__cxa_init_primary_exception`, RTTI/typeinfo records for fundamental, decimal, char8/16/32, floatN, bfloat16, `__float128`, pointer, and const-pointer types, plus CXXABI version-node marker objects.
- Static ABI objects: many `OBJECT` records are facet ids, guard variables, vtables, VTTs, typeinfo objects, typeinfo names, numeric limits constants, `ios_base` flags, locale category constants, error/future category objects, and version-node marker objects.
- TLS exports: the chunk ends with `std::__once_call` and `std::__once_callable` at `GLIBCXX_3.4.11`, the thread-local state used by `std::call_once` machinery.

## Control Flow

There is no source-level control flow in this file. The meaningful flow is the ordered ABI inventory:

1. Continues the `std::__cxx11::basic_string<wchar_t>` symbol family from the previous chunk.
2. Moves through C++11 locale facets and C++11 string buffer/string stream exports.
3. Lists classic locale, stream, `ios_base`, codecvt, numeric conversion, format, atomic wait, and runtime helper functions.
4. Switches into ABI metadata objects: version-node markers, typeinfo, typeinfo names, vtables, VTTs, facet ids, guard variables, numeric constants, and locale/ios static objects.
5. Ends at the final two TLS symbols for `std::call_once`.

At runtime, the `FUNC` entries imply behavior in the corresponding libstdc++ implementation objects, but this baseline file only checks that those symbols remain exported with the expected names and versions.

## State

The externally visible state in this chunk is ABI state rather than mutable program state in this text file:

- `OBJECT:0` entries model version-node marker exports such as `GLIBCXX_3.4.30` through `GLIBCXX_3.4.35` and `CXXABI_1.3.10` through later CXXABI nodes.
- Facet id objects and their guard variables preserve locale facet singleton identity and initialization ABI.
- Vtables, VTTs, RTTI objects, and typeinfo names preserve class layout, virtual dispatch, and RTTI ABI for stream, locale, exception, future, thread, PMR, and CXXABI-related types.
- Numeric limits and `ios_base` constants expose fixed object sizes and symbol names that downstream binaries may reference directly.
- TLS symbols expose per-thread storage hooks for once-call support.

Observed object-size distribution is broad: many constants are 1, 4, 8, 12, or 16 bytes; larger RTTI/vtable/typeinfo-name objects include sizes such as 52, 60, 64, 77, 140, 144, 148, and two 1028-byte entries.

## Dependencies

This chunk depends on libstdc++'s ABI generation and comparison machinery interpreting the line format exactly. Downstream consumers include ABI tests, symbol-diff tooling, package QA, and compatibility checks for the x32 multilib target.

Symbol families visible here depend on these implementation areas:

- `std::__cxx11` string and stringstream implementation headers/sources.
- Locale facet implementation, C locale glue, and facet cache objects.
- Iostream, streambuf, fstream, stringstream, and legacy strstream implementation.
- Codecvt and character conversion support, including char8/16/32, floatN, bfloat16, and `__float128` ABI support.
- C++ ABI runtime support for RTTI, exception handling, allocation/deallocation, and fundamental typeinfo.
- Thread/once-call support for TLS entries.
- Symbol version scripts that assign `GLIBCXX_*`, `CXXABI_*`, and `CXXABI_FLOAT128` versions.

## Risks

- ABI drift risk is high: changing any mangled name, size field, symbol kind, or version tag can break baseline comparisons and may signal an incompatible libstdc++ ABI change.
- The chunk mixes old and new ABI namespaces (`std::` and `std::__cxx11`). Incorrectly moving a symbol between them would affect binaries compiled with different string/list ABI settings.
- The x32 ABI uses 32-bit-sized parameters in many mangled signatures where LP64 builds may differ. Reusing this baseline for non-x32 targets would produce false failures.
- Object-size entries are architecture-sensitive. Vtables, RTTI records, guard variables, and constants must remain consistent with the x32 data model.
- Newer versioned exports such as `GLIBCXX_3.4.31` through `GLIBCXX_3.4.35` and `CXXABI_1.3.14`/`1.3.15` are easy to misclassify as accidental additions unless compared against the matching GCC/libstdc++ release expectations.
- Because this is a generated text baseline, hand-editing individual lines without regenerating from the target library can mask a real implementation or version-script problem.

## Unresolved Cross-Chunk References

- The line range begins mid-family: lines immediately before 3514 also contain `std::__cxx11::basic_string<wchar_t>::replace` overloads. Any merged report should treat the wide-string C++11 `basic_string` API as spanning the previous chunk boundary.
- This chunk is the end of the source file (`wc -l` reports 6162 lines), so there is no following chunk after the TLS entries.
- Many objects here are metadata companions for functions and classes that may have primary implementations listed in earlier chunks, especially vtables/typeinfo for stream, locale, exception, and CXXABI classes.
- Version-node marker objects in this chunk summarize symbol versions used across the whole file, not only this line range; their full meaning depends on all previous chunks.
- `std::__format`, atomic wait/notify helpers, float conversion helpers, and `ios_base_library_init` appear as small clusters here, but related templates, inline users, or caller-facing overloads may be represented elsewhere in the baseline or in source files outside this ABI inventory.

