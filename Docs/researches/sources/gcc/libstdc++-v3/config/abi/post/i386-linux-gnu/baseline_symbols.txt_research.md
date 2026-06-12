# Research: sources/gcc/libstdc++-v3/config/abi/post/i386-linux-gnu/baseline_symbols.txt

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_a4b5e5440556_0001: lines 1-3513
- chunk_fa6bd4fdf883_0002: lines 3514-6102

## Synthesized Findings

### chunk_a4b5e5440556_0001 lines 1-3513

# Chunk Research: chunk_a4b5e5440556_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/i386-linux-gnu/baseline_symbols.txt`
Line range: 1-3513

## Scope

This chunk is the first 3,513 entries of the i386 GNU/Linux libstdc++ ABI baseline symbol list. It is not executable C++ source; it is a generated/reference manifest used by libstdc++ ABI checks to verify which dynamic symbols are exported, and under which version nodes, for this target.

Every line in this range is a `FUNC:` record. The symbol names are Itanium C++ ABI mangled names, usually followed by an ELF symbol version such as `@@GLIBCXX_3.4`, `@@GLIBCXX_3.4.21`, or `@@CXXABI_1.3`. A few records use a single-`@` non-default version alias, especially for historical compatibility entries.

The chunk begins with C++20 module initializer symbols and transactional-memory clones for exception functions. It ends inside the `std::__cxx11::basic_string<wchar_t, ...>` member-function block, at a `replace` overload; the remaining wide-string replace/reserve/mutation/constructor entries continue after line 3513.

## APIs And Symbols Covered

### ABI manifest format

- `FUNC:<mangled-name>@@<version>` records the default exported definition for a function symbol at an ELF version node.
- `FUNC:<mangled-name>@<version>` records a non-default compatibility version for the same or related symbol.
- No data-object, TLS-object, typeinfo-object, or vtable records appear in this chunk; the prefix count for this range is exactly `FUNC 3513`.

### Major exported API families

- C++ module support:
  - `std` and `std.compat` module initializer symbols at `GLIBCXX_3.4.35`.
- Transactional memory clones:
  - `_ZGTt...` transaction clones for `std::exception`, `std::bad_exception`, `std::logic_error`, `std::runtime_error`, and derived standard exception constructors/destructors, mostly at `GLIBCXX_3.4.22` and `CXXABI_1.3.10`.
- C++ ABI runtime:
  - `__cxxabiv1` type-info hierarchy destructors and RTTI helper methods for class, pointer, function, array, enum, VMI, SI, and pointer-to-member type metadata.
  - `std::__exception_ptr::exception_ptr` constructors, assignment, comparison, reference accounting, cast/type-query helpers, and CXXABI versioned exception support.
  - `std::nested_exception`, `std::bad_array_length`, and `std::bad_array_new_length` destructor/`what()` exports.
- GNU extension namespaces:
  - `__gnu_debug` safe iterator, safe sequence, safe unordered container, and error formatter support.
  - `__gnu_parallel::_Settings`.
  - `__gnu_cxx` atomic add/exchange helpers, pool allocator internals, `stdio_sync_filebuf` overloads for `char` and `wchar_t`, verbose terminate handling, and cleanup/free-list helpers.
- Legacy copy-on-write string ABI:
  - `std::string` aliases (`_ZNSs`, `_ZNKSs`) and `std::basic_string<wchar_t>` aliases (`_ZNSbIw...`, `_ZNKSbIw...`) with constructors, assignment, append/insert/replace, iterators, capacity, find/compare, substring, C-string/data access, COW `_Rep` internals, and newer compatibility additions such as `starts_with`, `ends_with`, `string_view` conversion, and `reserve()`.
- New C++11 string ABI:
  - `std::__cxx11::basic_string<char, ...>` and the opening part of `std::__cxx11::basic_string<wchar_t, ...>`.
  - `std::__cxx11::basic_stringbuf`, `basic_stringstream`, `basic_istringstream`, and `basic_ostringstream` getters, setters, `view`, `str`, and allocator-visible exports.
- I/O stream and stream buffer APIs:
  - Narrow and wide `basic_istream`, `basic_ostream`, `basic_iostream`, `basic_filebuf`, `basic_ifstream`, `basic_ofstream`, `basic_fstream`, `basic_streambuf`, `basic_stringbuf`, `basic_stringstream`, `basic_istringstream`, and `basic_ostringstream` exports.
  - Legacy `istrstream`, `ostrstream`, and `strstreambuf` APIs.
  - `std::ios_base::failure`, sentry objects, extraction/insertion helpers, seek/tell/read/write/flush/putback operations, and streambuf pointer accessors.
- Locale and facet APIs:
  - `ctype`, `codecvt`, UTF conversion facets, `collate`, `messages`, `numpunct`, `moneypunct`, `money_get`, `money_put`, `num_get`, `num_put`, `time_get`, `time_put`, `*_byname` facets, and internal facet caches.
  - Both old ABI string-based facets and `std::__cxx11` string-based facets are represented.
- Filesystem:
  - `std::filesystem` and `std::filesystem::__cxx11` path, directory iterator, recursive directory iterator, `filesystem_error`, status, copy, canonicalization, current path, symlink, remove, rename, permissions, resize, last-write-time, space, and related overloads.
- Chrono/time-zone and random/system support:
  - `std::chrono::tzdb`, `time_zone`, and `tzdb_list` observer helpers.
  - `std::this_thread::__sleep_for`, `std::random_device`, `std::error_code`, `std::error_category`, `std::_V2::error_category`, and `std::hash` specializations.

## Versioning Surface

The range contains 3,513 function records. The largest version groups are:

- `@@GLIBCXX_3.4`: 1,584 records.
- `@@GLIBCXX_3.4.21`: 919 records, mainly C++11 ABI string, stream, locale, and exception additions.
- `@@GLIBCXX_3.4.26`: 368 records, heavily filesystem and string-view-era additions.
- `@@GLIBCXX_3.4.35`: 53 records, including module initializer entries, COW/string default-constructor constraint variants, `starts_with`/`ends_with`, and newer debug iterator const overloads.
- `@@CXXABI_1.3`: 48 records, plus smaller CXXABI nodes through `CXXABI_1.3.17`.
- Historical non-default aliases include 26 `@GLIBCXX_3.4` entries and one `@GLIBCXX_3.4.11` entry.

## Control Flow

There is no runtime control flow in this text file. Its operational flow is external:

1. The libstdc++ build or test machinery extracts exported symbols from a built shared library for the i386-linux-gnu target.
2. Extracted symbols are normalized into the same `FUNC:`/version format.
3. ABI-check tooling compares the generated list against this baseline.
4. Missing, added, or differently versioned symbols are treated as ABI changes that need review or baseline regeneration.

Within this chunk, ordering itself is meaningful for maintainability and comparison. Symbols are grouped by mangled-name sort order rather than by source module. That means semantic API families can span large ranges and can cross chunk boundaries.

## State And Data Dependencies

- Depends on the i386 GNU/Linux libstdc++ shared-library ABI, including target-specific mangling details such as 32-bit `size_t`/`unsigned int` encodings in string and stream APIs.
- Depends on GNU ELF symbol versioning and libstdc++ version scripts that assign `GLIBCXX_*` and `CXXABI_*` nodes.
- Depends on the Itanium C++ ABI name mangling used by GCC/libstdc++ on this target.
- Depends on libstdc++ dual ABI policy: both legacy COW string symbols and `std::__cxx11` symbols coexist.
- Depends on runtime-library implementation details that are intentionally exported for ABI stability, including internal helpers for facets, stream buffers, exception machinery, filesystem internals, debug iterators, and allocator pools.
- The baseline is consumed by ABI tests rather than by compiled library code, so the "state" is the expected exported symbol set and version assignment.

## Risks

- Accidental edits to any symbol spelling, prefix, or version node can create false ABI-test failures or mask real ABI regressions.
- Sorting or chunk-local regeneration is risky because semantic families are interleaved by mangled name and version aliases; preserving exact baseline order matters for clean diffs.
- The dual ABI surface is dense: old `std::string`/`std::wstring` COW symbols and new `std::__cxx11::basic_string` symbols often represent similar source-level APIs but must remain separately versioned.
- Single-`@` compatibility aliases must not be normalized to `@@`; doing so changes the default symbol version semantics.
- Some entries expose implementation internals, not public headers. Removing or renaming internal-looking symbols can still be an ABI break if they are exported in this baseline.
- The chunk boundary splits a coherent API group at line 3513, so reviewing this chunk alone is insufficient for complete `std::__cxx11::basic_string<wchar_t>` coverage.

## Unresolved Cross-Chunk References

- The `std::__cxx11::basic_string<wchar_t, std::char_traits<wchar_t>, std::allocator<wchar_t>>` block continues after line 3513. Line 3513 is a `replace` overload using mutable wide-character iterators and `wchar_t*` inputs; subsequent replacement overloads, reserve/mutation helpers, constructors, assignment, and concatenation exports are outside this chunk.
- Later chunks likely contain non-`FUNC` records such as object/typeinfo/vtable symbols if present in this baseline; this chunk cannot establish the full file prefix mix.
- Earlier/later semantic connections are visible for filesystem and stream APIs where const observers appear before mutating functions or vice versa; complete API-family validation requires merging adjacent chunks.
- Version-node interpretation depends on libstdc++ ABI/version-script files outside this baseline, especially for newer nodes such as `GLIBCXX_3.4.35` and CXXABI additions through `CXXABI_1.3.17`.


### chunk_fa6bd4fdf883_0002 lines 3514-6102

# Chunk Research: chunk_fa6bd4fdf883_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/i386-linux-gnu/baseline_symbols.txt`
Line range: 3514-6102

## Scope and Role

This chunk is the tail of the i386 GNU/Linux libstdc++ ABI baseline symbol list. It is not executable source code; it is a sorted ABI contract consumed by libstdc++ ABI-check tooling to verify that a built shared library exports the expected symbols, symbol sizes for data objects, and version nodes.

The chunk contains 2,589 entries:

- 1,133 `FUNC` entries for exported functions.
- 1,456 `OBJECT` entries for exported data, RTTI, vtables, typeinfo names, guard variables, version-node sentinels, constants, and facet IDs.

Line 3514 starts inside the exported `std::__cxx11::basic_string<wchar_t>` symbol family, so the first part of that family is in the previous chunk. Line 6102 is the end of the file and ends in wide-stream construction table exports.

## APIs and ABI Surface

The visible API surface is an ABI manifest rather than declarations. Each line has one of these forms:

- `FUNC:<mangled-name>@@<version-node>` for exported functions.
- `OBJECT:<size>:<mangled-name>@@<version-node>` for exported objects whose expected byte size is part of the baseline.
- `OBJECT:0:<version-node>` for exported version-node markers such as `CXXABI_1.3`.

Major symbol families in this chunk include:

- New C++11 ABI string and stringstream exports under `std::__cxx11`, including `basic_string<wchar_t>`, `basic_stringbuf`, `basic_stringstream`, `basic_istringstream`, and `basic_ostringstream` for `char` and `wchar_t`.
- Locale and facet exports for `collate`, `messages`, `numpunct`, `moneypunct`, `time_get`, `time_put`, `money_get`, `money_put`, `ctype`, and `codecvt`, including both old `std::` and new `std::__cxx11` ABI forms.
- Iostream, streambuf, filebuf, fstream, strstream, and `ios_base` symbols, including vtables, typeinfo, typeinfo names, and construction vtables.
- Exception, allocation, RTTI, and C++ ABI runtime entry points such as `__cxa_*`, `__dynamic_cast`, `__gxx_personality_v0`, sized/aligned `operator new/delete`, and typeinfo/vtable objects under `__cxxabiv1`.
- Error and system categories, future/thread/chrono support, atomic flag helpers, `from_chars`/`to_chars`, PMR memory-resource exports, filesystem error RTTI/vtables, and newer synchronization/format support.
- `std::numeric_limits` static data for many fundamental, character, decimal, and floating types.

Version nodes represented in this range span the long-lived ABI history: `GLIBCXX_3.4`, later `GLIBCXX_3.4.*` additions through `GLIBCXX_3.4.35`, `CXXABI_1.3` through later `CXXABI_1.3.*` additions, `CXXABI_FLOAT128`, and `CXXABI_TM_1`.

## Control Flow

There is no runtime control flow in this file. Operationally, the control flow is external:

- ABI tooling reads the baseline line by line.
- Each entry is classified as `FUNC` or `OBJECT`.
- The mangled symbol name, expected object size when present, and version node after `@@` are compared against the symbols emitted by the just-built libstdc++/libsupc++ shared objects for the i386-linux-gnu target.
- Any missing symbol, changed object size, unexpected version movement, or incompatible extra/removal result becomes an ABI-check failure or requires an intentional baseline update.

The file ordering groups related mangled-name ranges, so chunk boundaries are not semantic boundaries. This chunk begins mid-family in `basic_string<wchar_t>` and later transitions from `FUNC` entries to `OBJECT` entries at line 4647.

## State and Data Dependencies

State encoded by this chunk:

- Symbol kind: `FUNC` versus `OBJECT`.
- For objects, expected byte size on the i386 ABI. Examples include 1-byte boolean/static constants, 4-byte facet IDs and `numeric_limits` integer constants, 8-byte typeinfo references/guard variables, and larger vtables/typeinfo-name objects.
- Symbol version node, which records when an export entered or moved in the public ABI.
- Mangled names, including ABI-tagged names such as `std::__cxx11` and `B5cxx11`.

External dependencies:

- The baseline is architecture-specific to `config/abi/post/i386-linux-gnu`; sizes and symbol sets are not portable to other targets.
- Correct interpretation depends on the libstdc++ ABI-check scripts and the toolchain's demangler/linker symbol-version support.
- The mangled names depend on libstdc++ headers, template instantiations, libsupc++ runtime code, locale model, floating-type support, and configure-time target features such as float128/decimal/floating extensions.
- `GLIBCXX_*` and `CXXABI_*` version scripts elsewhere define the authoritative version-node hierarchy; this file records the post-build baseline for this target.

## Risks and Edge Cases

- The chunk has a dense mix of historical and current symbols. Removing or renaming a line can silently describe an ABI break rather than a harmless cleanup.
- `OBJECT:<size>` entries are i386-sensitive. Reusing this baseline for a different word size or ABI would create false failures because typeinfo, vtable, guard, and static data sizes differ across targets.
- New C++11 ABI symbols (`std::__cxx11` and ABI tags) coexist with legacy `std::` symbols. A change may need to preserve both families for backward compatibility.
- Version nodes are as important as symbol names. Moving a symbol from one `GLIBCXX_*` or `CXXABI_*` node to another changes dynamic-linker compatibility even when the mangled name is unchanged.
- The line range starts mid-`basic_string<wchar_t>` export group, so analysis of overload completeness must include the preceding chunk.
- The `OBJECT:0:CXXABI_*` version-node marker block starts in this chunk. These are not ordinary C++ objects; tooling must treat them as version-node exports rather than mangled data symbols.
- Float and decimal typeinfo entries use target-feature-sensitive manglings such as `DF128_`, `DF16_`, and `g` with `CXXABI_FLOAT128`; availability may depend on configured compiler/runtime support.
- Many entries are RTTI/vtable/typeinfo-name artifacts (`_ZTI*`, `_ZTS*`, `_ZTV*`, `_ZTT*`, `_ZGV*`). They look mechanical but are ABI-visible and must stay synchronized with class layout and emitted key functions.

## Unresolved Cross-Chunk References

- Lines before 3514 contain the start of the `std::__cxx11::basic_string<wchar_t>` function set and are needed to verify the full overload family.
- Earlier chunks likely contain the first half of this same baseline, including additional `std::__cxx11::basic_string<char>`, container, filesystem, regex, thread, and other libstdc++ exports.
- The version-script definitions that assign symbols to `GLIBCXX_*`, `CXXABI_*`, `CXXABI_FLOAT128`, and `CXXABI_TM_1` nodes are not in this chunk.
- The ABI comparison scripts that parse `FUNC`/`OBJECT` records and enforce object sizes are outside this file.
- Implementations for all exported functions and emitted RTTI/vtables live throughout libstdc++-v3/libsupc++; this chunk only records the expected post-build exported surface.

