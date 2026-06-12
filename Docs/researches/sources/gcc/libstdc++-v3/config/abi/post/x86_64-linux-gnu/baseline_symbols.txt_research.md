# Research: sources/gcc/libstdc++-v3/config/abi/post/x86_64-linux-gnu/baseline_symbols.txt

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_027083bd22f0_0001: lines 1-3513
- chunk_f9d27796d467_0002: lines 3514-6160

## Synthesized Findings

### chunk_027083bd22f0_0001 lines 1-3513

# Chunk Research: chunk_027083bd22f0_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/x86_64-linux-gnu/baseline_symbols.txt`  
Line range: 1-3513

## Scope and Role

This chunk is the first 3513 lines of the x86_64 GNU/Linux libstdc++ ABI baseline. It is generated data, not executable C++ source: every visible record is a `FUNC:` dynamic symbol entry with an ELF symbol-version suffix. The file is consumed by libstdc++'s ABI checking tests to compare the exported symbols from a newly built `libstdc++.so` against a known-good baseline for this target.

The visible range covers the beginning of the sorted function-symbol list through part of the `std::__cxx11::basic_string<wchar_t, ...>` export family. It does not include any `OBJECT:` or `TLS:` records; those begin later in the file. The range contains 3513 function records, while the full file has 6160 lines, so later chunks are required for the remaining functions and data symbols.

## Visible APIs and ABI Surface

- The first entries are C++20 module initializer symbols for `std` and `std.compat`, versioned `GLIBCXX_3.4.35`.
- Lines 3-71 list transactional-memory clone symbols for standard exception types such as `std::logic_error`, `std::runtime_error`, `std::bad_exception`, and `std::exception`, spanning `GLIBCXX_3.4.22` and `CXXABI_1.3.10`.
- Lines 72-101 expose C++ ABI RTTI type-info virtual destructor symbols under `__cxxabiv1`, including enum, array, class, pointer, function, single-inheritance, virtual-multiple-inheritance, fundamental, and pointer-to-member type-info classes.
- Early GLIBCXX support APIs include `__gnu_norm::_List_node_base`, `__gnu_debug` safe iterator/sequence/container helpers, `__gnu_parallel::_Settings`, `__gnu_cxx` atomic add/exchange helpers, pool allocator internals, `stdio_sync_filebuf` member functions, verbose termination support, and free-list/pool routines.
- The range includes many `std::basic_string<char, ...>` symbols from the old pre-C++11 ABI spelling (`Ss`) and the new `std::__cxx11::basic_string<char, ...>` ABI spelling. Covered operations include construction, destruction, assignment, append, insert, erase, replace, resize, reserve, capacity, indexing, iterators, `data`, `c_str`, comparison, find/rfind variants, starts/ends-with, and conversion to `basic_string_view`.
- The chunk includes visible exports for standard library subsystems beyond strings: `std::filesystem` paths and iterators, `std::chrono` timezone database/time-zone queries, `std::locale`, `std::ctype`, `std::num_get`, `std::num_put`, `std::moneypunct`, `std::messages`, `std::collate`, `std::codecvt`, and error category/code condition helpers.
- The range starts the `std::__cxx11::basic_string<wchar_t, ...>` non-const member family at line 3426 and ends at line 3513 in the middle of `replace` overload exports. The rest of this wide-string family is a cross-chunk continuation.

## Symbol Versions and State Encoded in the Data

- All visible records are exported function ABI commitments. The record prefix is `FUNC:` followed by the mangled symbol and its ELF version, usually with `@@` for the default version.
- The visible symbol-version set spans `CXXABI_1.3` through `CXXABI_1.3.17` and `GLIBCXX_3.4` through `GLIBCXX_3.4.35`.
- The largest visible version groups are `GLIBCXX_3.4` with 1584 entries, `GLIBCXX_3.4.21` with 919 entries, and `GLIBCXX_3.4.26` with 368 entries. These correspond respectively to long-standing exports, the C++11 ABI namespace transition, and later library facilities such as filesystem/string-view-related exports.
- This chunk also contains newer ABI additions, including `GLIBCXX_3.4.31`, `GLIBCXX_3.4.32`, `GLIBCXX_3.4.34`, and `GLIBCXX_3.4.35`, so it is not merely a historical baseline.
- At least one old string helper appears with a single `@GLIBCXX_3.4` non-default compatibility version adjacent to a newer default version: `std::basic_string<char, ...>::_M_check_length(...) const` has both a `GLIBCXX_3.4.5` default entry and a `GLIBCXX_3.4` compatibility entry in this chunk. This is important because ABI checks must preserve compatibility aliases, not just current default symbols.

## Control Flow

There is no runtime control flow in this file. The practical control flow is the ABI validation pipeline around it:

1. The `baseline_symbols` target points at the target-specific `config/abi/post/x86_64-linux-gnu/baseline_symbols.txt` file.
2. `scripts/extract_symvers` runs `readelf --symbols --wide` on the built shared library, filters dynamic non-local and non-undefined symbols, formats `FUNC`, `OBJECT`, and `TLS` records, sorts them, and writes the current symbol list.
3. The testsuite ABI driver builds `testsuite_abi_check.cc`, downloads the target baseline as `baseline_symbols.txt`, and compares the current extracted list with the baseline.
4. Any missing symbol, changed symbol size for object/TLS records, changed version tag, or unexpected exported symbol can become an ABI test failure depending on the checker rules.

Within this chunk, ordering is data-significant because the generated baseline is sorted. Moving entries by hand, dropping compatibility aliases, or changing version suffixes can affect deterministic comparisons even when the underlying symbol name still exists.

## Dependencies

- The baseline format depends on ELF dynamic symbol output from GNU `readelf` or the Solaris fallback parser in `extract_symvers.pl`.
- Symbol names depend on Itanium C++ ABI mangling, libstdc++ namespace/inline-namespace choices, and x86_64 GNU/Linux symbol version scripts.
- The `CXXABI_*` entries are tied to libsupc++/C++ runtime ABI support, including exception handling, RTTI, type-info classes, demangling, guard variables, and runtime helpers.
- The `GLIBCXX_*` entries are tied to libstdc++ implementation details as well as public APIs. Many exported symbols are internal-looking helpers (`_M_*`, `_S_*`, `_Rep`, `_Alloc_hider`) that are still ABI commitments once exported.
- The ABI checker depends on `sources/gcc/libstdc++-v3/testsuite/libstdc++-abi/abi.exp`, `sources/gcc/libstdc++-v3/testsuite/util/testsuite_abi_check.cc`, and `sources/gcc/libstdc++-v3/testsuite/util/testsuite_abi.cc` to interpret this generated data.

## Risks and Invariants

- This file is platform-specific. Symbols in this x86_64 Linux baseline should not be generalized to other libstdc++ targets with different object formats, enabled features, long-double modes, or version maps.
- Every visible line is an ABI promise. Removing, renaming, reversioning, or changing default-versus-compatibility status of a symbol can break old binaries or fail `make check-abi`.
- The chunk includes both old string ABI symbols and `std::__cxx11` string symbols. Confusing those families can hide regressions in dual-ABI support.
- Mangled names make overload distinctions non-obvious. Several entries demangle to similar constructors, destructors, assignment operators, and iterator overloads but differ by ABI-relevant parameter types, constness, constructor variant (`C1`/`C2`), or destructor variant (`D0`/`D1`/`D2`).
- Sorting and duplicate-looking entries are intentional. Constructor/destructor variants and version aliases can look redundant in demangled form but represent distinct exported ELF symbols.
- The range ends mid-family. Any summary or automated analysis that assumes the `std::__cxx11::basic_string<wchar_t, ...>` set is complete from this chunk alone will be wrong.

## Unresolved Cross-Chunk References

- Lines after 3513 continue the `std::__cxx11::basic_string<wchar_t, ...>` `replace` overload set and likely complete the wide-string member family.
- Later chunks contain `OBJECT:` and possible `TLS:` records, including vtables, typeinfo objects, locale facets, iostream globals, and other non-function ABI state not visible here.
- Full-file ABI conclusions require merging this chunk with the remaining 2647 lines to account for all exported functions and data symbols.
- This chunk does not show the source definitions for any exported symbol. Mapping entries back to implementation files requires cross-referencing libstdc++ headers, `.cc` sources, version scripts, and the generated shared library.


### chunk_f9d27796d467_0002 lines 3514-6160

# Chunk Research: chunk_f9d27796d467_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/x86_64-linux-gnu/baseline_symbols.txt`
Line range: 3514-6160

## Scope

This chunk is the final 2,647-line slice of the x86_64 GNU/Linux libstdc++ ABI baseline symbol list. It is data, not executable C++ source. Each row records one exported ABI surface entry in the form `FUNC:<mangled-symbol>@@<version>` or `OBJECT:<size>:<mangled-symbol-or-version-node>@@<version>`.

Within this line range:

- `FUNC` entries: 1,133 rows, from line 3514 through line 4646.
- `OBJECT` entries: 1,514 rows, from line 4647 through line 6160.
- The file ends at line 6160, so this chunk has no following chunk dependency.
- Version tags include `GLIBCXX_3.4` through `GLIBCXX_3.4.35`, many `CXXABI_1.3*` tags, `CXXABI_FLOAT128`, and `CXXABI_TM_1`.

## APIs And ABI Surfaces

The first visible group continues the C++11 ABI namespace `std::__cxx11::basic_string<wchar_t>` surface. It covers wide-string mutating and construction APIs such as `replace`, `reserve`, `_M_erase`, `_M_append`, `_M_assign`, `_M_create`, `_M_mutate`, `_S_assign`, `push_back`, constructors, destructors, assignment operators, `operator[]`, and `operator+=`. Most of these rows are tagged `GLIBCXX_3.4.21`, with newer additions such as no-argument `reserve()` under `GLIBCXX_3.4.29` and constrained default-constructor variants under `GLIBCXX_3.4.35`.

The next large API family is C++11 ABI locale and string stream support:

- `std::__cxx11::collate_byname`, `messages_byname`, `numpunct_byname`, `moneypunct_byname`, and `time_get_byname` for `char` and `wchar_t`.
- `std::__cxx11::basic_stringbuf`, `basic_istringstream`, `basic_ostringstream`, and `basic_stringstream` for both narrow and wide character instantiations.
- `basic_stringbuf` transfer helpers such as `__xfer_bufptrs`, `_M_update_egptr`, `_M_stringbuf_init`, `_M_sync`, `_M_pbump`, `seekoff`, `seekpos`, `overflow`, `pbackfail`, `showmanyc`, `underflow`, `str`, `swap`, move construction, allocator-aware construction, and move assignment.

The chunk also exports classic, pre-`std::__cxx11` iostream and locale symbols. Visible groups include `std::basic_ios`, `basic_istream`, `basic_ostream`, `basic_iostream`, file streams, string streams, deprecated `strstream` classes, locale facets such as `ctype`, `codecvt`, `collate`, `num_get`, `num_put`, `numpunct`, `messages`, `time_get`, `time_put`, `money_get`, `money_put`, and `moneypunct`, plus `std::has_facet` and `std::use_facet` instantiations.

Newer library surfaces visible in the chunk include:

- `std::to_chars` and `std::from_chars` floating-point overloads for `float`, `double`, `long double`, `_Float128`, float16 helper shims, and bfloat16 helper shims.
- `std::__format` formatting internals for narrow and wide formatting sinks and locale encoding conversion.
- `std::pmr::memory_resource` and `std::pmr::monotonic_buffer_resource` RTTI/vtables, with pool-resource typeinfo.
- `std::filesystem::filesystem_error` and `std::filesystem::__cxx11::filesystem_error` RTTI/vtables.
- `std::__future_base` state/result RTTI/vtables, `std::thread::_State`, `std::future_category`, and atomic flag helper functions.
- Global aligned/sized allocation and deallocation operators under both `GLIBCXX` and `CXXABI` version namespaces.

The C++ runtime ABI surface is present near the end of the function section. It includes `__cxa_allocate_exception`, catch/throw lifecycle functions, guard variable routines, vector construction/destruction helpers, `__dynamic_cast`, `__gxx_personality_v0`, pure/deleted virtual handlers, bad-array throw helpers, demangling, thread-local destructor registration, and transactional-memory cleanup.

The object section contains ABI version-node markers, exported data objects, RTTI objects, typeinfo names, VTTs, vtables, facet `id` objects, guard variables for facet IDs, numeric limits constants, `ios_base` constants, locale category constants, placeholders, `npos`, and other static exported state.

## Control Flow

There is no local control flow in this file chunk. The control behavior is implicit in how libstdc++ ABI validation tools consume the rows:

1. Build or install a target libstdc++ shared object.
2. Extract exported symbols and versions from that binary.
3. Compare the extracted symbol set against this baseline.
4. Treat removed, renamed, resized, or re-versioned baseline entries as ABI regressions unless explicitly accounted for by the ABI maintenance workflow.

Ordering still matters operationally because the baseline is maintained as a sorted, deterministic text artifact. This chunk transitions from function rows to object rows at line 4647. The first object records are zero-sized version-node entries such as `CXXABI_1.3`, followed by real exported object rows with sizes.

## State

The durable state represented by this chunk is the expected exported ABI for the configured target `x86_64-linux-gnu`. Important state dimensions are:

- Symbol kind: `FUNC` versus `OBJECT`.
- For objects, byte size recorded after `OBJECT:`.
- Mangled symbol spelling, including ABI namespace spelling such as `std::__cxx11`.
- Symbol version suffix, for example `GLIBCXX_3.4.21` or `CXXABI_1.3.11`.
- Static data contracts such as locale facet IDs, guard variables, `ios_base` flags, `locale` category constants, `numeric_limits` members, `basic_string::npos`, and vtable/typeinfo object sizes.

The object-size field is especially ABI-sensitive for RTTI, vtables, VTTs, and exported static data. Examples in this chunk include 8-byte facet IDs and guard variables, 40/56/72/80/88/96-byte vtables and RTTI-related objects, and zero-sized version-node markers.

## Dependencies

The visible symbols depend on the libstdc++ dual ABI layout. Both old `std::basic_string`/stream/facet symbols and C++11 ABI `std::__cxx11` symbols are present, so consumers and tests must preserve both families where the target promises backward compatibility.

The chunk also depends on the Itanium C++ ABI exported by libsupc++/libstdc++ on this platform. `__cxa_*`, `__gxx_personality_v0`, RTTI typeinfo names, vtables for `__cxxabiv1` classes, allocation operators, and exception helpers are part of that contract.

Locale and iostream entries depend on instantiated templates for both `char` and `wchar_t`, plus `istreambuf_iterator` and `ostreambuf_iterator` specializations. Their vtables, `id` objects, guard variables, and `use_facet`/`has_facet` functions must remain consistent with the actual facet class hierarchy.

Newer rows depend on feature-specific library code and compiler/runtime support:

- Floating `to_chars`/`from_chars` depends on the configured floating-point conversion implementation and `_Float128` support.
- `CXXABI_FLOAT128` entries encode target support for float128 ABI typeinfo.
- `std::format` internals depend on the library formatting implementation and locale conversion support.
- `std::pmr`, filesystem, future/thread, and atomics depend on their corresponding libstdc++ source components and platform threading/atomic configuration.

## Risks

Because this is a baseline file, the highest risk is accidental ABI drift. Removing a row, changing a mangled spelling, changing an object size, or moving a symbol to a different version tag can break compatibility for already-built binaries.

The line range starts in the middle of the `std::__cxx11::basic_string<wchar_t>` symbol family. Analysis of wide-string ABI completeness must include the preceding chunk because constructors, member functions, non-member operators, and static data for related string types are split across chunk boundaries.

The object rows are easy to underestimate because many are compiler-emitted support symbols rather than hand-written APIs. Vtables, VTTs, typeinfo, typeinfo names, facet IDs, and guard variables are still externally visible ABI and should not be pruned as "metadata" without checking ABI policy.

The dual ABI symbols are a compatibility hazard. A change that appears to update only C++11 `std::__cxx11` APIs can still require corresponding old-ABI rows, stream insertion/extraction overloads, typeinfo, or static data to remain stable.

Version-tag additions from newer standards are interleaved with older baseline entries. For example, `GLIBCXX_3.4.29`, `GLIBCXX_3.4.31`, `GLIBCXX_3.4.34`, and `GLIBCXX_3.4.35` rows coexist with `GLIBCXX_3.4` and `GLIBCXX_3.4.21`. Regenerating or sorting the file with a different toolchain could produce noisy changes if version-node handling differs.

The final object section contains target- and configuration-sensitive symbols such as `_Float128`, `char8_t` codecvt objects, filesystem errors, PMR resources, and format internals. These are likely to vary across target triples or GCC/libstdc++ versions and should be reviewed before copying this baseline to another configuration.

## Unresolved Cross-Chunk References

The preceding chunk is needed to understand the complete `std::__cxx11::basic_string<wchar_t>` API group because this chunk begins at `replace` overloads rather than at the start of the class's exported member set.

The preceding chunk likely also contains earlier function rows for `std::__cxx11::basic_string<char>`, locale facets, stream classes, exception classes, and other API groups whose object rows appear in this chunk. Many vtables and typeinfo objects here refer to classes whose constructors, destructors, or virtual members may be listed outside this chunk.

No following chunk exists, so unresolved references after line 6160 are not cross-chunk within this file. Any remaining resolution must come from earlier chunks or from the libstdc++ source files that define the exported symbols.

