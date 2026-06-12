# Research: sources/gcc/libstdc++-v3/config/abi/post/s390-linux-gnu/baseline_symbols.txt

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_3abb482e8368_0001: lines 1-3430
- chunk_a9f4ab038b8c_0002: lines 3431-6084

## Synthesized Findings

### chunk_3abb482e8368_0001 lines 1-3430

# Chunk Research: chunk_3abb482e8368_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/s390-linux-gnu/baseline_symbols.txt`
Line range: 1-3430

## Scope

This chunk is the first 3,430 lines of the s390 GNU/Linux libstdc++ ABI baseline symbol list. It is not executable C++ implementation; it is a target-specific ABI manifest used by libstdc++ ABI-check tooling to compare a built shared library's exported symbols against the expected baseline.

Every record in this range is a `FUNC:` entry. There are no `OBJECT:`, TLS, vtable-size, typeinfo-size, or version-node object rows in this chunk. Each line records a mangled Itanium C++ ABI function symbol and its ELF symbol version, using `@@` for the default exported version and single `@` for compatibility aliases.

The chunk begins with transactional-memory clones for standard exception operations and ends inside the new C++11 ABI `std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char>>` block at `push_back(char)`. Constructors, assignment operators, concatenation operators for that char string family, and the subsequent wide-string family continue after line 3430.

## APIs And Symbol Families

Visible ABI record format:

- `FUNC:<mangled-name>@@<version-node>` records a default exported function symbol.
- `FUNC:<mangled-name>@<version-node>` records a non-default compatibility symbol version. This chunk has 26 single-`@` compatibility entries, all for historical `GLIBCXX_3.4` aliases.

Major function families visible in this chunk:

- Transactional-memory clones: `_ZGTt...` exports for `std::exception`, `std::bad_exception`, `std::logic_error`, `std::runtime_error`, and derived standard exception constructors, destructors, and `what()` functions at `GLIBCXX_3.4.22` and `CXXABI_1.3.10`.
- C++ ABI runtime support: `__cxxabiv1` RTTI type-info class destructors and helper methods for class, pointer, function, array, enum, single-inheritance, virtual-multiple-inheritance, fundamental, and pointer-to-member type metadata.
- GNU extension and debug support: `__gnu_debug` safe iterator/sequence/unordered-container bookkeeping, `__gnu_parallel::_Settings`, `__gnu_cxx` atomic add/exchange helpers, pool allocator internals, `stdio_sync_filebuf` for `char` and `wchar_t`, verbose terminate handling, cleanup/free-list helpers, and normal/debug list node operations.
- Legacy string ABI: old COW `std::string` (`Ss`) and `std::basic_string<wchar_t>` (`SbIw...`) const and non-const operations, including find/compare, iterators, capacity, C-string/data access, append/assign/insert/replace, COW `_Rep` internals, and compatibility aliases.
- I/O and stream support: `basic_ios`, `basic_istream`, `basic_ostream`, `basic_iostream`, `basic_streambuf`, file buffers, file streams, string buffers, string streams, deprecated strstreams, sentry objects, formatted extractors/inserters, unformatted input/output, seek/tell/sync, and narrow/wide variants.
- Locale and facet support: `locale`, locale implementation internals, `ctype`, `codecvt`, UTF conversion facets, `collate`, `messages`, `numpunct`, `moneypunct`, `money_get`, `money_put`, `num_get`, `num_put`, `time_get`, `time_put`, by-name facets, and facet caches.
- Filesystem and system APIs: `std::filesystem` and `std::filesystem::__cxx11` path/status/directory/error exports, `std::error_code`, `std::error_category`, and related category helpers.
- Threading, timing, and PMR: `std::thread`, `std::this_thread::__sleep_for`, condition/future-related support visible by mangled family, `std::chrono` clocks, and `std::pmr` memory-resource and pool-resource exports at `GLIBCXX_3.4.26`.
- New C++11 string ABI: the chunk reaches the opening part of `std::__cxx11::basic_string<char, ...>` member functions, including internal allocation/mutation helpers, string-view wrapper helpers, iterators, element access, append/assign/insert/replace/reserve, and `push_back`.

## Versioning Surface

This range contains exactly 3,430 `FUNC` records. The largest visible version groups are:

- `GLIBCXX_3.4`: 1,610 records.
- `GLIBCXX_3.4.21`: 800 records, largely dual-ABI `std::__cxx11`, filesystem/string/stream/locale additions.
- `GLIBCXX_3.4.26`: 361 records, including PMR, filesystem, string-view-era helpers, and newer string/stream overloads.
- `GLIBCXX_LDBL_3.4`: 184 records, reflecting s390 long-double-sensitive stream, locale, numeric, and conversion exports.
- `GLIBCXX_3.4.22`: 69 records, including transactional-memory exception clones and related additions.
- `GLIBCXX_3.4.9`: 51 records and `CXXABI_1.3`: 48 records.
- Smaller groups include `GLIBCXX_3.4.10`, `3.4.11`, `3.4.14`, `3.4.15`, `3.4.17`, `3.4.18`, `3.4.19`, `3.4.20`, `3.4.23`, `3.4.25`, and CXXABI nodes through `CXXABI_1.3.11`.

The absence of newer nodes such as `GLIBCXX_3.4.35` in this chunk distinguishes this s390 baseline from newer target baselines in adjacent research reports.

## Control Flow

There is no runtime control flow in this text file. The relevant operational flow is the ABI-check pipeline:

1. libstdc++ tooling builds or inspects the s390 GNU/Linux shared library.
2. Exported dynamic symbols are extracted with their symbol kind and ELF version binding.
3. The extracted list is normalized into the same `FUNC:`/`OBJECT:` baseline format.
4. ABI comparison tooling reads this file line by line and checks that required exported symbols, names, and version nodes match.
5. Any missing, added, renamed, re-versioned, or default-version-changed symbol represents ABI drift unless intentionally accepted with a regenerated baseline.

Ordering is still meaningful even though the rows are declarative. The file is sorted/grouped by mangled symbol spelling and symbol kind rather than source module, so semantic API families can be split across distant ranges and chunk boundaries.

## State And Data Dependencies

- The state encoded by this chunk is the expected exported function ABI for `s390-linux-gnu`: symbol kind, exact mangled name, default or compatibility version marker, and version node.
- The target directory makes this baseline s390-specific. Mangled forms and version membership depend on this target's ABI choices for pointer and integer sizes, `wchar_t`, long double, glibc locale/FILE structures, threading primitives, and ELF symbol versioning.
- The list depends on the Itanium C++ ABI mangling used by GCC/libstdc++ for this target.
- It depends on libstdc++ and libsupc++ version scripts that assign `GLIBCXX_*`, `GLIBCXX_LDBL_*`, and `CXXABI_*` nodes.
- It reflects libstdc++ dual ABI policy: legacy COW string symbols and new `std::__cxx11` symbols coexist and must remain separately exported when present.
- It includes internal-looking implementation exports such as `_M_*`, `_S_*`, facet caches, COW string `_Rep` helpers, filebuf internals, debug iterator state, and allocator-pool support. Once exported in the baseline, these are ABI state even if they are not user-facing source APIs.

## Risks And Invariants

- Exact text matters. A one-character mangling edit, prefix change, or version-node change can make ABI tests fail or can hide a real ABI regression.
- `@@` and `@` are not interchangeable. The 26 single-`@` compatibility aliases must not be normalized to default `@@` entries.
- Constructor/destructor forms (`C1`, `C2`, `D0`, `D1`, `D2`) and overloads that demangle similarly are distinct dynamic symbols and must not be deduplicated by display name.
- The dual string ABI is easy to misread: old `Ss`/`SbIw...` COW strings and new `std::__cxx11::basic_string` exports represent related source-level operations but separate ABI commitments.
- `GLIBCXX_LDBL_*` entries are especially target-sensitive. Copying version distributions or long-double-related rows from another architecture baseline would be unsafe for s390.
- The chunk is function-only. Later object entries, if present in this file, may carry size-sensitive ABI state that cannot be inferred from this chunk.
- Manual editing is high risk because this is generated/reference data. Changes should normally follow from libstdc++ ABI tooling and version-script review, not local reshuffling.

## Unresolved Cross-Chunk References

- The `std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char>>` function family continues immediately after line 3430 with constructors, destructor, assignment, indexing, and concatenation exports.
- The `std::__cxx11::basic_string<wchar_t, ...>` block begins after the char-string continuation and is outside this assigned range.
- Later chunks are needed to determine whether this s390 baseline contains `OBJECT:` entries for RTTI, vtables, facet IDs, iostream globals, version-node markers, and object sizes.
- Source implementations for every exported symbol live elsewhere in libstdc++-v3 and libsupc++; this baseline records ABI obligations but not function bodies.
- The version scripts and ABI-check scripts that define and consume `GLIBCXX_*`, `GLIBCXX_LDBL_*`, and `CXXABI_*` nodes are outside this chunk.


### chunk_a9f4ab038b8c_0002 lines 3431-6084

# Chunk Research: chunk_a9f4ab038b8c_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/s390-linux-gnu/baseline_symbols.txt`
Line range: 3431-6084

## Scope

This chunk is the tail of the s390 GNU/Linux libstdc++ ABI baseline symbol file. It is not executable C++ source; it is a generated/exported ABI manifest used by libstdc++ ABI checks to compare the currently built shared library against the expected public symbol set for this target.

The range contains 2,654 symbol records:

- 1,172 `FUNC` records from lines 3431-4602.
- 1,482 `OBJECT` records from lines 4603-6084.

The chunk starts in the middle of the `std::__cxx11::basic_string<char>` function export cluster and ends at EOF with small 8-byte RTTI/VTT/typeinfo-related objects.

## Record Format and APIs

Visible records use two primary formats:

- `FUNC:<symbol>@@<version>` or occasionally `FUNC:<symbol>@<version>` for exported functions and versioned compatibility aliases.
- `OBJECT:<size>:<symbol>@@<version>` for exported data objects, with the recorded object size in bytes.

The "APIs" in this file are ABI-level exports rather than source-level functions. They include mangled C++ names, C symbols such as `tanl`, ABI runtime symbols, and version nodes such as `GLIBCXX_3.4`, `GLIBCXX_3.4.21`, `CXXABI_1.3`, and `GLIBCXX_LDBL_3.4`.

Major version-node counts visible in this chunk:

- `GLIBCXX_3.4`: 1,275 records.
- `GLIBCXX_3.4.21`: 758 records, dominated by the C++11 ABI namespace `std::__cxx11`.
- `CXXABI_1.3`: 161 records.
- `GLIBCXX_LDBL_3.4`: 84 records for long-double/ldbl128-specific exports.
- `GLIBCXX_3.4.26`: 68 records, including newer `string_view`, filesystem, `char8_t`/Unicode codecvt, and related C++17/C++20-era ABI additions.
- Additional smaller groups cover `GLIBCXX_3.4.6`, `.9`, `.10`, `.11`, `.14`, `.15`, `.17`, `.19`, `.20`, `.22`, `.23`, and CXXABI minor versions through `CXXABI_1.3.12`.

## Function Export Surface

The function section covers these main API families:

- `std::__cxx11::basic_string<char>` and `std::__cxx11::basic_string<wchar_t>` constructors, destructors, assignment, concatenation, iterators, mutation helpers, allocator helpers, `string_view` bridge helpers, and internal `_M_*` operations. The chunk begins in the `char` constructor/operator portion and then contains the full visible `wchar_t` cluster.
- `std::__cxx11::basic_stringbuf`, `basic_istringstream`, `basic_ostringstream`, and `basic_stringstream` for `char` and `wchar_t`, including constructors, destructors, move/swap, `str`, seek, sync, overflow/underflow, and buffer pointer transfer helpers.
- `std::__cxx11` locale facets and by-name facets, including `collate`, `numpunct`, `moneypunct`, `time_get`, `money_get`, `money_put`, `messages`, and their `char`/`wchar_t` variants.
- Legacy non-`__cxx11` locale facets, codecvt facets, iostream/stringstream/streambuf facets, and facet lookup wrappers such as `std::has_facet` and `std::use_facet`.
- Exception and error machinery, including constructors/destructors and methods for `logic_error`, `runtime_error`, `system_error`, `future_error`, `regex_error`, `ios_base::failure`, nested exceptions, bad casts, allocation errors, and related error categories.
- Future/thread support symbols, including shared state/result bases and thread state exports.
- CXXABI and runtime symbols for exceptions, RTTI, guard variables, array allocation cookies, demangling-related ABI support, and transaction-memory ABI marker `CXXABI_TM_1`.
- Long-double compatibility exports under `__gnu_cxx_ldbl128`, especially `num_get`, `num_put`, `money_get`, and `money_put` facets.
- Mathematical long-double aliases near the end of the function section, ending with `tanl@GLIBCXX_3.4` at line 4602.

Because this is a baseline file, these function entries do not define implementations. They pin the expected externally visible function names and version tags emitted by the s390 libstdc++ shared library.

## Object Export Surface

The object section starts at line 4603 with version marker objects and then lists public data symbols grouped mostly by object size. Major visible object families include:

- ABI version nodes and marker objects such as `CXXABI_1.3`, `GLIBCXX_3.4`, `GLIBCXX_3.4.21`, and `GLIBCXX_LDBL_3.4`.
- RTTI objects, typeinfo names, vtables, and VTTs for standard exception types, locale facets, stream classes, filesystem errors, future/thread internals, codecvt facets, and ABI runtime types.
- Static facet IDs and guard variables for locale facets, including both legacy `std::` and C++11 ABI `std::__cxx11` variants.
- `std::numeric_limits` constants for built-in integral and floating types, including 1-byte boolean-like traits and 4-byte constants such as digits, radix, exponent limits, denorm style, and rounding style.
- `std::ios_base` flag/openmode/seekdir/state objects such as `in`, `out`, `app`, `trunc`, `beg`, `cur`, `end`, `goodbit`, `badbit`, `failbit`, formatting flags, and related constants.
- `std::locale` category constants and ctype table-size/id exports.
- `std::__cxx11::basic_string<char/wchar_t>::npos` and other compatibility data symbols.
- Long-double `__gnu_cxx_ldbl128` facet IDs, vtables, typeinfo names, and guard variables.
- Filesystem-related objects for `std::filesystem::filesystem_error` and its C++11 ABI variant under `GLIBCXX_3.4.26`.

Observed object categories from demangled names include roughly 508 typeinfo records, 237 typeinfo-name records, 185 vtables, 27 VTTs, 48 guard variables, 481 `numeric_limits` records, 115 facet/category ID records, 65 codecvt-related records, and 40 ldbl128-related records.

## Control Flow

There is no runtime control flow in this chunk. The practical control flow is the libstdc++ ABI validation flow:

1. Build or inspect the target `libstdc++.so` for s390 GNU/Linux.
2. Extract exported dynamic symbols, their symbol type, object size where relevant, mangled name, and ELF symbol version.
3. Compare that extracted symbol list against this baseline.
4. Treat missing symbols, unexpected new symbols, changed object sizes, or changed version nodes as ABI-significant differences unless the baseline is intentionally regenerated.

Within the file, ordering is meaningful for readability and reproducibility but not algorithmic execution. The chunk has a hard record-kind transition from `FUNC` to `OBJECT` between lines 4602 and 4603.

## State and Data

The state represented by this chunk is the target ABI contract:

- Exported function names and their exact GLIBCXX/CXXABI symbol versions.
- Exported object names, exact byte sizes, and symbol versions.
- Coexistence of old ABI `std::` exports and new ABI `std::__cxx11` exports.
- Architecture/configuration-specific ABI details for s390, including 4-byte object sizes for many constants and ldbl128-specific version namespaces.

The file does not mutate state. Its effect comes from being consumed by tests and release tooling that enforce symbol stability.

## Dependencies

This chunk depends on several external contracts:

- ELF dynamic symbol versioning, including `@@` default-version syntax and single-`@` compatibility-version syntax.
- GCC/libstdc++ ABI version namespaces: `GLIBCXX_*`, `CXXABI_*`, and `GLIBCXX_LDBL_*`.
- Itanium C++ ABI mangling for constructors, destructors, RTTI, vtables, VTTs, typeinfo names, guard variables, and template instantiations.
- libstdc++ dual ABI conventions, especially `std::__cxx11` symbols introduced under `GLIBCXX_3.4.21`.
- s390 target ABI choices that affect symbol availability, object size, long-double handling, and which baseline file is selected.
- libstdc++ ABI checking scripts and build rules outside this file that parse and compare `baseline_symbols.txt`.

## Risks and Edge Cases

- The chunk begins mid-cluster, so the full `std::__cxx11::basic_string<char>` export family must be merged with the previous chunk to avoid undercounting or mischaracterizing that API group.
- Object sizes are ABI-significant. A source change that preserves a symbol name but changes an exported object's size can still break this baseline.
- Single-`@` compatibility aliases, such as the long-double math symbols near the function tail, should not be normalized blindly to `@@`; the distinction matters for default versus non-default symbol versions.
- The large `GLIBCXX_3.4` and `GLIBCXX_3.4.21` groups mix old and new ABI surfaces. Reordering or filtering by namespace alone can miss compatibility exports.
- CXXABI and GLIBCXX symbols are interleaved in the object tail. Tools that assume this file is only libstdc++ namespace symbols would miss runtime ABI entries.
- Long-double/ldbl128 symbols under `GLIBCXX_LDBL_3.4` and `CXXABI_LDBL_1.3` are target-configuration-sensitive and should be compared only against compatible s390 long-double configurations.
- Demangling is useful for research but the baseline itself must preserve exact mangled spelling. Regenerating from demangled names would lose constructor/destructor variants, ABI tags, and version syntax.
- `GLIBCXX_3.4.26` entries include newer library features such as filesystem errors, `char8_t`/Unicode codecvt specializations, and `string_view` bridges; removing feature configuration may appear as many missing symbols in this chunk.

## Unresolved Cross-Chunk References

- Lines before 3431 contain the beginning of the `std::__cxx11::basic_string<char>` cluster and all earlier symbol groups. The complete per-file ABI inventory must include that earlier range.
- The scripts or makefile targets that generate and consume `baseline_symbols.txt` are outside this chunk, so parsing behavior and failure reporting are inferred from libstdc++ ABI baseline conventions rather than visible here.
- Implementation definitions for every symbol are elsewhere in libstdc++ and libsupc++; this chunk only records exported ABI names.
- The target configuration that produced the s390 baseline, including long-double mode and enabled library features, is not encoded here beyond the resulting symbol/version set.
- Whether any symbol in this chunk is intentionally retained only for backward compatibility requires comparison with version scripts and adjacent baseline files outside this requested range.

