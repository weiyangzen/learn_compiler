# Research: sources/gcc/libstdc++-v3/config/abi/post/s390x-linux-gnu/baseline_symbols.txt

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_c08c92998c77_0001: lines 1-3455
- chunk_f67e11ff5535_0002: lines 3456-6466

## Synthesized Findings

### chunk_c08c92998c77_0001 lines 1-3455

# Chunk Research: chunk_c08c92998c77_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/s390x-linux-gnu/baseline_symbols.txt`
Line range: 1-3455

## Scope

This chunk is the opening slice of the s390x Linux GNU libstdc++ ABI baseline symbol list. It contains 3,455 exported function-symbol records and no variables, aliases, or comments. Every visible line has the form:

`FUNC:<mangled-symbol>@@<version>` or, for non-default historical symbol versions, `FUNC:<mangled-symbol>@<version>`.

The range starts at the first symbol in the file, `FUNC:_ZGIW3std@@GLIBCXX_3.4.35`, and ends at `FUNC:_ZNSt7__cxx1110moneypunctIwLb1EEC2Em@@GLIBCXX_3.4.21`. The next chunk continues the same `std::__cxx11::moneypunct<wchar_t, true>` group and then enters `std::__cxx11::basic_string<char>` mutating internals.

## APIs And ABI Surface

- The chunk records public ABI, not implementation. Its main API role is to define expected exported symbols for the libstdc++ shared library on s390x-linux-gnu.
- All 3,455 entries are `FUNC` symbols.
- Version tags visible in this range span old and new libstdc++/C++ ABI epochs: `GLIBCXX_3.4`, `GLIBCXX_3.4.1` through selected later versions up to `GLIBCXX_3.4.35`, `GLIBCXX_LDBL_3.4`, `GLIBCXX_LDBL_3.4.7`, `GLIBCXX_LDBL_3.4.10`, and `CXXABI_1.3` through selected later `CXXABI_1.3.x` tags.
- The most frequent versions in this slice are `GLIBCXX_3.4` with 1,610 entries, `GLIBCXX_3.4.21` with 700 entries, `GLIBCXX_3.4.26` with 356 entries, and `GLIBCXX_LDBL_3.4` with 184 entries.
- Major C++ ABI families include `__cxxabiv1` RTTI helpers, `std::type_info`, exception base classes, `std::exception_ptr`, and `bad_array_new_length`/`bad_array_length`.
- Transactional memory clone symbols appear at the start through `_ZGTt...` entries for `std::exception`, `std::logic_error`, `std::runtime_error`, and derived standard exception constructors/destructors/`what()` members.
- libstdc++ extension families include `__gnu_debug` safe iterator/container bookkeeping, `__gnu_parallel::Settings`, `__gnu_cxx` atomic helpers, pool allocators, verbose terminate handling, and `stdio_sync_filebuf`.
- Standard library families include old ABI `std::string`/`std::wstring` (`std::string` mangled as `Ss`, `std::basic_string<wchar_t>` mangled as `SbIw...`) and new ABI `std::__cxx11::basic_string`/string stream/locale symbols.
- Filesystem API coverage is substantial: path queries and mutators, directory iterators, recursive directory iterators, `filesystem_error`, and non-member operations such as `copy`, `copy_file`, `remove`, `remove_all`, `rename`, `status`, `canonical`, `weakly_canonical`, `relative`, `proximate`, `space`, and symlink/hard-link functions. Both old path ABI and `std::filesystem::__cxx11` path variants are visible.
- Locale/facet API coverage includes `ctype`, `collate`, `messages`, `numpunct`, `moneypunct`, `money_get`, `money_put`, `num_get`, `num_put`, `time_get`, `time_put`, and internal facet caches for both `char` and `wchar_t`.
- s390x long-double ABI coverage is visible through `std::__gnu_cxx_ldbl128` numeric and money facets. These expose `__float128`-related overloads under `GLIBCXX_LDBL_*` version namespaces.
- Modern C++ library additions in this range include `std::pmr` memory resources, `std::chrono` time-zone database and clock APIs, `std::condition_variable`, `std::thread`, futex helpers, `std::filesystem`, and C++20 string APIs such as `starts_with`, `ends_with`, string-view conversions, and string-stream `view()`.

## Control Flow

There is no executable control flow in this chunk. The file is a declarative ABI baseline consumed by libstdc++ ABI checking infrastructure.

The effective workflow around this file is external:

- Build or test infrastructure extracts symbols from a produced libstdc++ shared object for the target.
- Extracted symbols are compared against this baseline for expected name, kind, and symbol-version compatibility.
- A missing baseline symbol can indicate an ABI regression; a new unrecorded symbol can indicate an intentional ABI addition, configuration drift, or an accidental export.
- Default-version markers (`@@`) and non-default historical markers (`@`) affect dynamic linker compatibility expectations and must be preserved exactly.

Within this chunk, ordering is lexical/ABI-list ordering rather than runtime execution order. Adjacent symbols are often members of the same class or overload family, but there are no branches, loops, calls, or direct data transformations.

## State And Data Effects

- The chunk mutates no runtime state and defines no storage in compiled code.
- Its state is repository metadata: the expected ABI contract for `libstdc++.so` on s390x-linux-gnu.
- The symbol version suffix is semantically important state. It records when an ABI entry became available and whether it is the default symbol version.
- Repeated C1/C2 constructor symbols and D0/D1/D2 destructor symbols reflect Itanium C++ ABI entry points and are intentional distinct ABI records.
- Old and new ABI families coexist. For example, `std::string`/`std::wstring` COW-era symbols and `std::__cxx11::basic_string` SSO/new-ABI symbols both appear, preserving dual ABI compatibility.
- The chunk includes architecture/configuration-specific ABI shape for s390x, especially long-double facets under `GLIBCXX_LDBL_*` and newer `GLIBCXX_3.4.35` additions such as `std::__cow_string`, C++20 string predicates, and newer clock symbols.

## Dependencies

- The file depends on the libstdc++ ABI checking conventions used under `libstdc++-v3/config/abi/post/<target>/baseline_symbols.txt`.
- Symbol names follow the Itanium C++ ABI mangling scheme and GNU symbol versioning syntax.
- Version namespaces depend on libstdc++ version scripts and C++ ABI version scripts that assign exports to `GLIBCXX_*`, `GLIBCXX_LDBL_*`, and `CXXABI_*`.
- The visible API families depend on many libstdc++ implementation areas outside this file: exception handling, RTTI, debug containers, allocators, locale/facet implementation, iostreams, filesystem, chrono, threads, condition variables, PMR, and old/new string ABIs.
- ABI consumers depend on linker and dynamic loader behavior for default (`@@`) versus non-default (`@`) version bindings.
- The baseline is target-specific. Porting or comparing it to another architecture requires accounting for s390x ABI choices, especially long-double and platform filesystem/thread support.

## Risks And Invariants

- Symbol spelling is the core invariant. Any mangled-name change, missing prefix, changed namespace, or altered overload signature changes the ABI record.
- Version tags are equally critical. Moving a symbol from one `GLIBCXX_*`/`CXXABI_*` version to another, or changing `@@` to `@`, can break ABI compatibility even if the demangled function name is unchanged.
- Constructors and destructors must not be deduplicated by a naive parser. `C1`, `C2`, `D0`, `D1`, and `D2` entries are separate ABI entry points.
- Old ABI and new ABI symbols must remain side by side where present. Removing old `Ss`/`SbIw...` entries or new `std::__cxx11` entries would break different classes of client binaries.
- The `GLIBCXX_LDBL_*` entries are configuration-sensitive. They should not be treated as generic duplicates of ordinary `num_get`, `num_put`, `money_get`, or `money_put` facets.
- The chunk boundary is not semantically aligned. It cuts through the `std::__cxx11::moneypunct<wchar_t, true>` constructor/destructor cluster; the matching destructor entries continue immediately after line 3455.
- Because this is a generated or mechanically maintained baseline, manual edits are high risk unless paired with an intentional ABI change and target-specific symbol regeneration.
- A text-only review cannot prove that implementations still match these symbols; it only identifies the ABI contract recorded by this source slice.

## Unresolved Cross-Chunk References

- The remainder of the baseline file is outside this chunk, including the continuation of `std::__cxx11::moneypunct<wchar_t, true>` immediately after line 3455.
- Later chunks are needed to see the rest of `std::__cxx11::basic_string`, containers, algorithms, iostream globals, data/object symbols if any, vtables/typeinfo objects, and remaining ABI families.
- The version scripts or generation tooling that produced these records are outside this file range.
- The ABI test harness that consumes this baseline is not visible in this chunk.
- The implementation definitions for all exported symbols are elsewhere in libstdc++ and libsupc++; this chunk cannot resolve behavior, exception guarantees, locking behavior, filesystem semantics, or locale data handling.
- Whether every visible `GLIBCXX_3.4.35` symbol is intentionally new for this target requires comparison with the release/version-script context outside this chunk.


### chunk_f67e11ff5535_0002 lines 3456-6466

# Chunk Research: chunk_f67e11ff5535_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/s390x-linux-gnu/baseline_symbols.txt`
Line range: 3456-6466

## Scope and Format

This chunk is a flat ABI baseline segment for the s390x GNU/Linux libstdc++ target. It contains exported symbol records, not executable code. Each record has a symbol kind prefix, a mangled symbol name, and an ELF symbol version after `@@`. `FUNC:` rows describe exported callable symbols. `OBJECT:<size>:` rows describe exported data symbols, vtables, typeinfo objects, typeinfo names, guard variables, version marker nodes, and constant objects with the recorded ABI size.

The requested line range contains 3,011 records:

- 1,432 `FUNC` records from lines 3456-4887.
- 1,579 `OBJECT` records from lines 4888-6466.

Line 4888 is the only kind transition in this chunk, from functions to objects.

## API Surface

The first part of the chunk is dominated by `std::__cxx11` ABI exports introduced for the dual C++11 ABI. It begins in the middle of the locale facet area with `std::__cxx11::moneypunct<wchar_t, true>` destructors, then lists the exported members of `std::__cxx11::basic_string<char>` and `std::__cxx11::basic_string<wchar_t>`. These include internal storage helpers (`_M_destroy`, `_M_dispose`, `_M_create`, `_M_mutate`, `_M_set_length`), iterator/range construction helpers, mutating APIs (`append`, `assign`, `insert`, `replace`, `erase`, `resize`, `push_back`, `pop_back`, `reserve`), element access (`at`, `front`, `back`, `data`, `operator[]`), constructors, destructors, and assignment operators. Newer version tags appear on selected string helpers, such as `GLIBCXX_3.4.29` for no-argument `reserve`, `GLIBCXX_3.4.31` for cold replace helpers, `GLIBCXX_3.4.32` for allocation helpers, `GLIBCXX_3.4.34` for pointer construction variants, and `GLIBCXX_3.4.35` for default-construction constraint variants.

The next visible family covers `std::__cxx11` string-buffer and string-stream classes for `char` and `wchar_t`: `basic_stringbuf`, `basic_stringstream`, `basic_istringstream`, and `basic_ostringstream`. The exported set includes `str()` accessors, move-aware `str()` overloads, constructors taking open modes, allocators, strings, moved stream buffers, destructors, and move assignment/swap operations. Many of the move and allocator-aware stream-buffer overloads are tagged `GLIBCXX_3.4.29`, showing that this baseline captures later ABI additions as separate versioned symbols.

Locale and formatting exports are also substantial. The chunk lists `std::__cxx11` locale facets and byname facets for collate, messages, numpunct, time_get, money_get, money_put, and moneypunct, plus non-`__cxx11` locale facet instantiations. It includes many explicit `has_facet`, `use_facet`, and `__try_use_facet` instantiations for both old and new locale-facet types. There are s390x long-double-specific `std::__gnu_cxx_ldbl128` facet exports under `GLIBCXX_LDBL_*`, including num_get, num_put, money_get, and money_put support.

Other functional API clusters visible in the chunk include:

- `std::__detail` waiting and notification helpers and `std::__format` helpers under newer `GLIBCXX_3.4.34` and `GLIBCXX_3.4.35` tags.
- List-node and tree-node implementation helpers such as `_List_node_base` operations.
- Iostream, streambuf, filebuf, basic_ios, istream, ostream, fstream, stringstream, and old strstream functions.
- Exception and error helpers, including `std::__throw_*`, `std::error_category` operations, exception pointer support, nested exception support, and future category exports.
- Character conversion APIs such as `std::from_chars` and `std::to_chars` for floating-point types, including long-double variants under `GLIBCXX_LDBL_3.4.29` and half/bfloat helper exports under `GLIBCXX_3.4.31`.
- C++ ABI runtime exports such as `__cxa_*` functions, RTTI support helpers, exception handling hooks, and `__cxa_tm_cleanup`.

The object section begins with zero-sized version marker nodes for `CXXABI_*`, `CXXABI_LDBL_1.3`, `CXXABI_TM_1`, `GLIBCXX_*`, and `GLIBCXX_LDBL_*`. It then lists ABI data objects including vtables (`_ZTV*`), typeinfo objects (`_ZTI*`), typeinfo names (`_ZTS*`), VTT tables (`_ZTT*`), initialization guard variables (`_ZGV*`), `std::locale::id` objects, `std::numeric_limits` constants, placeholders, iostream flags, codecvt objects, `std::pmr` RTTI/vtables, and CXXABI typeinfo objects for fundamental, array, function, enum, class, pointer, pointer-to-member, and floating extended types.

## Control Flow

There is no source-level control flow in this chunk. The practical control flow is in the downstream ABI checking pipeline:

1. Build libstdc++ for the s390x-linux-gnu target.
2. Extract exported dynamic symbols from the built library.
3. Normalize symbol records into the `FUNC:` and `OBJECT:<size>:` baseline format.
4. Compare the generated symbol list against this file.
5. Report missing symbols, unexpected new exports, symbol-version changes, or object-size changes as ABI drift.

Within this chunk the ordering is meaningful for deterministic comparison: callable exports are listed first, then object exports. The object section starts with version-node markers before concrete ABI objects, and later object rows are sorted by mangled name/size ordering conventions used by the baseline generator. Consumers should treat the file as data for exact comparison, not as a script.

## State and ABI Contracts

The persistent state represented here is the expected exported ABI for one target. Important state dimensions are:

- Symbol existence: each row records an expected externally visible symbol.
- Symbol kind: `FUNC` versus `OBJECT` is part of the ABI contract.
- Object size: the integer after `OBJECT:` is significant for vtables, typeinfo objects, constants, and locale ids.
- Symbol version: the suffix after `@@` binds each symbol to a GLIBCXX, CXXABI, GLIBCXX_LDBL, CXXABI_LDBL, or CXXABI_TM version namespace.
- Dual ABI separation: old `std::` and new `std::__cxx11` symbols coexist and must not be collapsed.
- s390x long-double ABI: `GLIBCXX_LDBL_*`, `CXXABI_LDBL_1.3`, and `__gnu_cxx_ldbl128` symbols encode target-specific long-double behavior.

Version distribution in this line range is broad. The largest groups are `GLIBCXX_3.4` with 1,275 entries, `GLIBCXX_3.4.21` with 858 entries, `CXXABI_1.3` with 161 entries, and `GLIBCXX_LDBL_3.4` with 84 entries. The chunk also records later additions up to `GLIBCXX_3.4.35` and `CXXABI_1.3.17`, plus zero-sized version marker rows for `GLIBCXX_3.4.33` even where no non-marker symbol using that version is visible in this range.

## Dependencies

This baseline depends on GCC/libstdc++ ABI generation and test machinery outside this chunk, especially tooling that extracts, demangles for diagnostics, and compares exported ELF symbols. The visible records depend conceptually on:

- libstdc++ implementation headers and sources for strings, streams, locales, futures, format, charconv, memory resources, exceptions, and system errors.
- libsupc++ and the Itanium C++ ABI runtime for `__cxa_*`, RTTI, vtables, and exception support symbols.
- GNU symbol version scripts that assign `GLIBCXX_*`, `CXXABI_*`, and long-double-specific version nodes.
- s390x target configuration, including the long-double and `__float128` ABI choices reflected by `GLIBCXX_LDBL_*`, `CXXABI_LDBL_1.3`, `_Float*`, and `__float128` typeinfo/numeric-limits symbols.
- Locale, iostream, and codecvt implementation details whose facet ids, guard variables, typeinfo, and vtables are externally visible.

## Risks

The main risk is accidental ABI drift. Removing, renaming, changing the version of, or changing the object size of any row can break binary compatibility for existing s390x libstdc++ users or cause ABI tests to fail. This chunk is especially sensitive because it includes both user-visible APIs and implementation details that are nonetheless exported ABI, such as `basic_string` internals, vtables, RTTI objects, facet ids, guard variables, and numeric-limits constants.

Dual-ABI entries are a second risk. Similar-looking old `std::basic_string`/locale symbols and new `std::__cxx11` symbols must remain distinct. A change that appears to be an implementation cleanup can accidentally remove one ABI family or bind a symbol to the wrong version node.

The s390x long-double rows carry target-specific risk. The `__gnu_cxx_ldbl128`, `GLIBCXX_LDBL_*`, and `CXXABI_LDBL_*` symbols must match the target's long-double mode and symbol-version script. Cross-target edits copied from another architecture baseline could silently encode the wrong long-double ABI.

The object rows are easy to misread because zero-sized version-node records are mixed with real exported data objects. Automated checks must preserve the difference between version marker objects, vtables, typeinfo, guard variables, and constants. Object-size changes may be intentional only when backed by an accepted ABI policy update.

## Unresolved Cross-Chunk References

This chunk starts in the middle of a symbol family. Earlier chunks are needed to see the preceding `std::__cxx11::moneypunct` and possibly other locale facet function exports before line 3456.

This chunk ends while locale facet `id` objects are still being listed. Later chunks are needed to see the remaining object exports after line 6466, including any continuation of locale ids, guard variables, vtables, typeinfo names, and versioned objects.

Whole-file context is required to confirm global sort order, total symbol counts, and whether every zero-sized version marker has matching non-marker symbols elsewhere in the file. It is also needed to determine whether apparent gaps, such as version nodes visible in this range without corresponding non-marker rows in the same range, are normal because their concrete symbols appear in other chunks.

