# Research: sources/gcc/libstdc++-v3/config/abi/post/x86_64-linux-gnu/32/baseline_symbols.txt

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_93241550d05e_0001: lines 1-3513
- chunk_5872642dc4a7_0002: lines 3514-6102

## Synthesized Findings

### chunk_93241550d05e_0001 lines 1-3513

# Chunk Research: chunk_93241550d05e_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/x86_64-linux-gnu/32/baseline_symbols.txt`
Line range: 1-3513

## Scope

This chunk is the first 3,513 lines of the 32-bit x86 GNU/Linux libstdc++ ABI baseline stored under the x86_64 target directory. The full file has 6,102 lines, so this range is a prefix of a larger target-specific symbol manifest, not a complete ABI inventory.

Every visible line is a `FUNC:` record. There are no `OBJECT:` records, comments, declarations, executable statements, or local definitions in this range. Each record names one expected exported dynamic function symbol, preserving the Itanium C++ ABI mangled spelling and an ELF symbol-version suffix such as `@@GLIBCXX_3.4`, `@@GLIBCXX_3.4.21`, or `@@CXXABI_1.3`.

The chunk begins with module initializer and transactional-memory clone entries, then covers CXXABI RTTI and exception helper functions, GNU debug/parallel/allocator internals, old ABI string/stream/locale families, filesystem and chrono additions, and a large portion of the C++11 ABI `std::__cxx11::basic_string` family. The boundary stops inside the wide-character `std::__cxx11::basic_string<wchar_t>` function group.

## APIs And ABI Surface

The file does not implement C++ APIs directly. Its interface is the line-oriented ABI baseline consumed by libstdc++ ABI tests for `x86_64-linux-gnu/32`.

Visible symbol families include:

- C++ module initializer symbols for `std` and `std.compat` at `GLIBCXX_3.4.35`.
- Transactional-memory clone symbols for standard exception constructors, destructors, and `what()` methods, mainly at `GLIBCXX_3.4.22` and `CXXABI_1.3.10`.
- CXXABI RTTI implementation functions under `__cxxabiv1`, including type-info destructors, catch checks, upcasts, dynamic casts, pointer catches, and function/pointer classification.
- GNU implementation namespaces: `__gnu_norm::_List_node_base`, `std::__norm::_List_node_base`, `__gnu_debug::_Safe_iterator_base`, `_Safe_sequence_base`, `_Safe_unordered_container_base`, `__gnu_parallel::_Settings`, and `__gnu_cxx` atomic, pool allocator, stdio filebuf, terminate, and free-list helpers.
- Old ABI `std::basic_string<char>` and `std::basic_string<wchar_t>` symbols, including copy-on-write `_Rep` helpers, constructors, assignment, append, insert, replace, search, comparison, accessors, `string_view` conversion helpers, and newer `starts_with` / `ends_with` additions.
- C++11 ABI `std::__cxx11::basic_string<char>` and `std::__cxx11::basic_string<wchar_t>` symbols, including SSO/internal storage helpers, allocator hiders, `__sv_wrapper`, constructors, mutation/search/accessor operations, range constructors, `data()`, `reserve()`, and default-constructor constraint symbols added at `GLIBCXX_3.4.35`.
- Stream and streambuf APIs for narrow and wide `basic_ios`, `basic_istream`, `basic_ostream`, `basic_iostream`, `basic_filebuf`, fstreams, stringbufs, stringstreams, old `strstream`, and `__gnu_cxx::stdio_sync_filebuf`.
- Locale and facet surfaces for `ctype`, `codecvt`, `collate`, `messages`, `moneypunct`, `money_get`, `money_put`, `numpunct`, `num_get`, `num_put`, `time_get`, `time_put`, `__timepunct`, and their `_byname` and `std::__cxx11` variants.
- Filesystem exports at `GLIBCXX_3.4.26`, including `path`, directory iterators, canonical/relative/proximate functions, status queries, file operations, symlink/hard-link helpers, permissions, timestamps, and `filesystem_error`.
- Newer library feature exports for `std::chrono` clocks and time-zone database APIs, `std::random_device`, `std::pmr` memory resources, futures, `condition_variable`, error categories, codecvt UTF conversions, atomic futex waits, and standard exception classes.

All 3,513 records in this chunk are function records. The largest visible symbol-version groups are `GLIBCXX_3.4` with 1,610 entries, `GLIBCXX_3.4.21` with 919 entries, `GLIBCXX_3.4.26` with 368 entries, and `GLIBCXX_3.4.35` with 53 entries. CXXABI versions range from `CXXABI_1.3` through `CXXABI_1.3.17`.

## Control Flow

There is no executable control flow in this text file. Runtime behavior belongs to the libstdc++ and libsupc++ implementation files that define the listed symbols.

The operational flow implied by this chunk is external ABI checking:

1. The libstdc++ testsuite selects this target-specific `baseline_symbols.txt`.
2. Symbol extraction tooling records the current shared library's exported symbols in comparable `FUNC:` / `OBJECT:` form.
3. The ABI checker compares current exports against this baseline by exact symbol kind, mangled name, version binding, and object size where object records exist.
4. Missing, extra, renamed, re-versioned, or resized symbols are treated as ABI drift unless an intentional baseline update accompanies the library change.

Within this chunk, line order is manifest order, not a call graph. Names such as `do_get`, `_M_extract`, `_M_insert`, constructors, destructors, and virtual facet functions describe exported implementation entry points, but the baseline itself only records that they must be present with the specified version tags.

## State And Data

The state represented here is immutable ABI expectation data for one target configuration. Each visible record contains:

- Kind: always `FUNC` in this range.
- Symbol identity: exact mangled name, preserving overload signatures, namespace ABI tags, constructor/destructor variants (`C1`, `C2`, `D0`, `D1`, `D2`), template instantiations, and reference qualifiers.
- Version binding: a required `GLIBCXX_*` or `CXXABI_*` node. Most entries use the default-version marker `@@`; some compatibility aliases use single `@`.

The chunk is highly stateful at the ABI level even though it has no local variables. The old copy-on-write string ABI (`Ss` / `SbIw...`) and newer C++11 ABI namespace (`std::__cxx11::*`) deliberately coexist. The manifest also preserves historical compatibility aliases, for example selected `basic_string`, stream `ignore`, `is_open`, `condition_variable::wait`, and iterator increment entries with older non-default versions.

## Dependencies

- The baseline depends on libstdc++ ABI-check tooling, including symbol extraction scripts and the testsuite ABI checker that parse and compare these records.
- Version tags depend on libstdc++ and libsupc++ version scripts, especially the `GLIBCXX_*` and `CXXABI_*` symbol-version maps.
- The represented exports come from many implementation areas outside this file: exception classes, RTTI runtime, debug-mode containers, parallel-mode settings, allocators, strings, streams, locales, filesystem, chrono/time-zone support, random devices, futures, synchronization primitives, and PMR memory resources.
- The path `x86_64-linux-gnu/32` indicates a 32-bit ABI baseline under the x86_64 GNU/Linux configuration. Pointer size, ABI layout, enabled features, and target library configuration affect which symbols are present and how later `OBJECT:` sizes are recorded.
- Complete interpretation requires the remaining lines of the same baseline file, because this chunk only contains the function-prefix portion of the manifest.

## Risks

Manual edits are high risk. A one-character mangling typo, changed `@`/`@@` marker, dropped compatibility alias, or incorrect version node can make ABI tests fail or hide a real binary compatibility regression.

Demangled names can be misleading. Constructor/destructor variants, old/new ABI string variants, narrow/wide overloads, allocator overloads, rvalue-qualified `str()` overloads, and version aliases can look similar but are distinct ABI records.

The dual ABI string surface must not be deduplicated. Old ABI `std::basic_string` symbols and new ABI `std::__cxx11::basic_string` symbols serve different binary compatibility roles and are expected to coexist.

The chunk includes newer version nodes through `GLIBCXX_3.4.35`, including module initializer symbols, default-constructor constraint symbols, string `starts_with` / `ends_with`, chrono clock exports, and `__cow_string` helpers. Backporting, removing, or re-versioning these symbols without coordinated version-script and baseline updates would alter the advertised ABI.

This first chunk contains only functions. Later chunks may contain the remaining function entries plus `OBJECT:` records for version nodes, typeinfo, vtables, facet IDs, guard variables, and exported static data. A per-file ABI conclusion based only on this range would be incomplete.

## Unresolved Cross-Chunk References

Lines 3514-6102 continue this same baseline. The immediate continuation is needed to finish the `std::__cxx11::basic_string<wchar_t>` family and to cover any remaining function exports and object records.

The implementation bodies for the listed symbols live outside this manifest in libstdc++ and libsupc++ sources. This chunk identifies exported ABI obligations, not the algorithms behind strings, streams, locales, filesystem, chrono, exceptions, or RTTI.

The version-script rules assigning `GLIBCXX_*` and `CXXABI_*` tags are not visible in this chunk. Confirming whether a symbol belongs to a given version node requires cross-checking the relevant libstdc++/libsupc++ version maps.

The generated current-symbol file for an actual `x86_64-linux-gnu/32` build is outside this source range. Verifying whether this baseline still matches a build requires running the ABI extraction and comparison workflow.


### chunk_5872642dc4a7_0002 lines 3514-6102

# Chunk Research: chunk_5872642dc4a7_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/x86_64-linux-gnu/32/baseline_symbols.txt`
Line range: 3514-6102

## Scope

This chunk is a slice of the 32-bit x86_64-linux-gnu libstdc++ ABI baseline symbol list. It is declarative ABI data, not executable source code. Each record describes an exported ABI symbol by kind (`FUNC` or `OBJECT`), optional object size, mangled name, and symbol-version node such as `GLIBCXX_3.4.21` or `CXXABI_1.3`.

The chunk contains 2,589 records:

- 1,133 `FUNC` records, from lines 3514-4646.
- 1,456 `OBJECT` records, from lines 4647-6102.
- No TLS records in this line range.

## APIs And ABI Surface

The function section begins in the middle of the `std::__cxx11::basic_string<wchar_t>` family. Lines 3514-3534 continue wide-string replacement, reserve, erase, append, assignment, creation, mutation, and push-back exports. Constructors, destructors, assignment operators, indexing, and concatenation-style operators follow. Most of these are versioned at `GLIBCXX_3.4.21`, marking the C++11 string ABI, with newer overloads at `GLIBCXX_3.4.26`, `GLIBCXX_3.4.29`, and `GLIBCXX_3.4.35`.

The dominant exported APIs visible in this chunk are:

- C++11 ABI string and string-stream APIs under `std::__cxx11`, including `basic_string`, `basic_stringbuf`, `basic_stringstream`, `basic_istringstream`, and `basic_ostringstream` for `char` and `wchar_t`.
- Locale and facet APIs, including `collate`, `messages`, `numpunct`, `moneypunct`, `money_get`, `money_put`, `time_get`, `time_put`, `codecvt`, `ctype`, `num_get`, and `num_put`, in both legacy `std::` and C++11 `std::__cxx11` forms.
- Stream extraction and insertion overloads for strings, character pointers, characters, manipulators, and `std::complex`.
- Runtime support exports such as virtual/non-virtual thunks for stream destructors, global `operator new`/`operator delete` overloads, aligned/sized delete overloads under CXXABI versions, atomic flag helper functions, `from_chars`/`to_chars` floating-point helpers, wait/notify internals, and formatting internals.
- ABI objects for version nodes, placeholders, `numeric_limits` constants, locale category constants, facet IDs, guard variables, vtables, VTTs, RTTI objects, and RTTI names.

The object section includes 55 zero-sized version-node marker objects such as `OBJECT:0:GLIBCXX_3.4.*`, `OBJECT:0:CXXABI_1.3.*`, `OBJECT:0:CXXABI_FLOAT128`, and `OBJECT:0:CXXABI_TM_1`. These encode available version namespaces in the baseline and are part of ABI validation even though they are not ordinary data objects.

## Control Flow

There is no control flow in this file chunk. The apparent ordering is a sorted or generated ABI-symbol ordering. Semantic flow should be inferred as export grouping only:

1. Continued `std::__cxx11::basic_string<wchar_t>` member exports at the chunk start.
2. C++11 locale/string-buffer/string-stream class member exports.
3. Locale facet `use_facet` and `__try_use_facet` template instantiations.
4. Stream operators, destructor thunks, allocation/deallocation operators, atomics, formatting, wait/notify, and char-conversion helpers.
5. Object exports for ABI version nodes and static data/metadata.
6. RTTI, vtable, VTT, and typeinfo-name exports at the chunk end.

## State And Data

The `OBJECT` records are the state-bearing ABI commitments in this chunk. They include object sizes, which are architecture- and ABI-sensitive on this 32-bit baseline. Important groups include:

- `std::numeric_limits<T>` static constants for fundamental, Unicode, floating, and extended floating types. Sizes include many 1-byte boolean traits and 4-byte integer-like constants.
- `std::placeholders::_1` through at least `_29` entries in this chunk, represented as 1-byte objects.
- Locale/facet identity objects such as `std::*::id`, `std::__cxx11::*::id`, and their 8-byte guard variables.
- Public constants from `std::locale` and `std::ios_base`, including open modes, seek dirs, format flags, state bits, and locale category masks.
- Vtables and typeinfo for iostream, streambuf, locale facet, codecvt, exception, future, thread, pmr, and C++ ABI runtime types.
- Typeinfo and typeinfo-name records for fundamental, pointer, decimal, fixed-width character, `_Float*`, `__float128`, and `std::bfloat16_t` types.

The largest object sizes visible are 1028-byte objects, likely large exported locale/cache tables. Any change to these object names, sizes, or version tags would be ABI-significant.

## Dependencies

This baseline slice depends on several ABI and library contracts:

- GNU symbol versioning: records are versioned against `GLIBCXX_3.4` through `GLIBCXX_3.4.35`, plus `CXXABI_1.3` through newer CXXABI nodes, `CXXABI_FLOAT128`, and `CXXABI_TM_1`.
- Itanium C++ ABI naming and runtime metadata: constructors/destructors, thunks, vtables, VTTs, RTTI objects, and typeinfo-name symbols use Itanium ABI mangling and layout expectations.
- libstdc++ dual ABI: both legacy `std::basic_string`/streams and C++11 `std::__cxx11` string/locale/stream exports appear, so consumers may link against either ABI family.
- 32-bit target layout: object sizes such as 4-byte `npos`, 8-byte typeinfo pointers/guard variables, and vtable sizes are specific to this baseline target.
- C library and platform interfaces are indirectly visible through `__mbstate_t`, stdio filebufs, atomics, allocation functions, and floating conversion helpers.

## Risks

The primary risk in this chunk is accidental ABI drift. Because this is a baseline file, changes are usually expected only when intentionally updating the libstdc++ ABI baseline for the target. Risk areas include:

- Dropping or renaming any `std::__cxx11` string/stream/facet symbol can break binaries built against the C++11 libstdc++ ABI.
- Changing symbol-version assignments is high risk. For example, moving a `GLIBCXX_3.4.21` export to a newer node would make old binaries fail to resolve it.
- Object-size changes in `OBJECT:<size>:` records can indicate layout or data-definition changes. This is especially sensitive for vtables, VTTs, typeinfo, guard variables, facet IDs, `numeric_limits`, and public constants.
- Constructor/destructor duplicate-looking entries are often distinct ABI forms (`C1`/`C2`, `D0`/`D1`/`D2`) after demangling. They should not be deduplicated by demangled text alone.
- The chunk includes newer C++ library surfaces such as formatting internals, wait/notify internals, `from_chars` for floating types, `char8_t` codecvt objects, `_Float*`, `__float128`, and `std::bfloat16_t` RTTI. These depend on recent GCC/libstdc++ and target feature configuration.
- The zero-sized version-node objects are easy to misclassify as irrelevant, but they are part of the ABI baseline comparison.

## Unresolved Cross-Chunk References

- The chunk starts at line 3514 inside the `std::__cxx11::basic_string<wchar_t>::replace` overload set. Lines immediately before this chunk contain earlier wide-string copy/move and replacement overloads, so full coverage of the wide-string API family requires the previous chunk.
- The chunk ends at line 6102 on VTT records for `std::basic_istream` and `std::basic_ostream`. Additional VTT, vtable, or RTTI records may continue in the following chunk.
- Many families are only partially visible here because this file is one large generated ABI listing. The merged per-file report should reconcile adjacent chunks for complete symbol families: `basic_string`, `basic_stringbuf`, locale facets, iostreams, typeinfo, vtables, and version-node objects.
- The report cannot infer the generator script, expected sort order, or whether differences are intentional without comparing this baseline to its generation inputs and adjacent architecture baselines.

