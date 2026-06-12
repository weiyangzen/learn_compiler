# Research: sources/gcc/libstdc++-v3/config/abi/post/alpha-linux-gnu/baseline_symbols.txt

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_7c06f7789053_0001: lines 1-3427
- chunk_8c36a77f1c54_0002: lines 3428-6154

## Synthesized Findings

### chunk_7c06f7789053_0001 lines 1-3427

# Chunk Research: chunk_7c06f7789053_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/alpha-linux-gnu/baseline_symbols.txt`
Line range: 1-3427

## Scope And Role

This chunk is the first 3427 lines of the Alpha GNU/Linux libstdc++ post-baseline ABI symbol list. It is generated/reference data, not executable C++ source. Every visible line is a `FUNC:` record containing one exported mangled function symbol plus an ELF symbol-version suffix such as `@@GLIBCXX_3.4`, `@@GLIBCXX_3.4.21`, `@@CXXABI_1.3`, or `@@GLIBCXX_LDBL_3.4`.

The file is used by the libstdc++ ABI tests as the expected exported symbol baseline for the `alpha-linux-gnu` target. The test harness extracts current symbols from the built `libstdc++.so`, downloads this baseline as `baseline_symbols.txt`, and runs `abi_check --check-verbose current_symbols.txt baseline_symbols.txt`.

This chunk covers early and middle portions of the symbol list, including transaction clone symbols, C++ ABI runtime type-info helpers, debug iterator internals, GNU extensions, legacy and C++11 string APIs, filesystem APIs, iostream/file internals, locale facets, concurrency APIs, polymorphic memory resources, and the beginning of non-const `std::__cxx11::basic_string<char>` members. The line range ends mid-family at a `basic_string<char>::replace` overload, so the `std::__cxx11::basic_string<char>` surface continues in the next chunk.

## APIs And Symbol Surface

The visible API surface is represented by exported ABI symbols rather than source declarations. All 3427 visible entries are `FUNC` entries.

Major symbol families visible in this chunk include:

- Transaction-memory clones prefixed `_ZGTt`, including clones for `std::exception`, `std::bad_exception`, `std::logic_error`, `std::runtime_error`, and derived standard exception constructors/destructors. These are mostly versioned at `GLIBCXX_3.4.22` or `CXXABI_1.3.10`.
- C++ ABI support under `__cxxabiv1`, including type-info class destructors and virtual helper methods such as catch, upcast, dynamic cast, and pointer catch hooks. These bind mostly to `CXXABI_1.3`.
- GNU implementation namespaces, including `__gnu_debug` safe iterator/sequence bookkeeping, `__gnu_parallel::Settings`, `__gnu_cxx` atomic helpers, pool allocator internals, `stdio_sync_filebuf`, verbose terminate handling, and free-list/pool helpers.
- Legacy string ABI symbols for `std::string` and `std::wstring` mangled as `Ss` and `SbIw...`, including search, compare, iterator, capacity, mutation, constructors, destructors, and internal `_Rep` helpers.
- C++11 ABI string symbols under `std::__cxx11::basic_string`, including const and non-const operations for `char` and `wchar_t`, small-string/internal storage helpers, string-view conversions, allocator hiders, construction helpers, and mutation helpers.
- Filesystem symbols under both `std::filesystem` and `std::filesystem::__cxx11`, including path decomposition/query methods, directory iterators, recursive directory iterators, path list internals, and shared pointer support for internal directory stacks.
- I/O and file buffer internals, including `std::__basic_file<char>`, iostream sentries, stream buffer operations, and `stdio_sync_filebuf` overloads for narrow and wide characters.
- Locale and facet infrastructure, including `std::locale`, `std::locale::_Impl`, `std::locale::facet`, `std::ctype`, `ctype_byname`, money/time/num caches, `moneypunct` and `moneypunct_byname`, and codecvt UTF-8/UTF-16 base classes.
- Concurrency and time APIs, including `std::thread`, `std::condition_variable_any`, `std::chrono` clocks, future/function exception destructors, and `std::__atomic_futex_unsigned_base`.
- Memory-resource APIs under `std::pmr`, including resource accessors and synchronized/unsynchronized pool resource allocation, deallocation, release, constructors, and destructors.

The symbols are C++ name-mangled. For example, visible entries demangle to APIs such as `transaction clone for std::logic_error::logic_error(char const*)`, `__cxxabiv1::__class_type_info::~__class_type_info()`, `std::filesystem::path::lexically_normal() const`, `std::__basic_file<char>::sys_open(int, std::_Ios_Openmode)`, `std::pmr::synchronized_pool_resource::do_allocate(unsigned long, unsigned long)`, and `std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::replace(unsigned long, unsigned long, char const*, unsigned long)`.

## Version Tags And ABI State

The chunk records a mixed historical ABI surface. The visible version-tag distribution is:

- `CXXABI_1.3`: 48 symbols
- `CXXABI_1.3.3`: 15 symbols
- `CXXABI_1.3.5`: 3 symbols
- `CXXABI_1.3.8`: 8 symbols
- `CXXABI_1.3.10`: 5 symbols
- `CXXABI_1.3.11`: 1 symbol
- `GLIBCXX_3.4`: 1610 symbols
- `GLIBCXX_3.4.1`: 1 symbol
- `GLIBCXX_3.4.2`: 5 symbols
- `GLIBCXX_3.4.4`: 12 symbols
- `GLIBCXX_3.4.5`: 26 symbols
- `GLIBCXX_3.4.6`: 4 symbols
- `GLIBCXX_3.4.7`: 1 symbol
- `GLIBCXX_3.4.9`: 51 symbols
- `GLIBCXX_3.4.10`: 41 symbols
- `GLIBCXX_3.4.11`: 42 symbols
- `GLIBCXX_3.4.13`: 20 symbols
- `GLIBCXX_3.4.14`: 38 symbols
- `GLIBCXX_3.4.15`: 42 symbols
- `GLIBCXX_3.4.16`: 8 symbols
- `GLIBCXX_3.4.17`: 10 symbols
- `GLIBCXX_3.4.18`: 9 symbols
- `GLIBCXX_3.4.19`: 2 symbols
- `GLIBCXX_3.4.20`: 1 symbol
- `GLIBCXX_3.4.21`: 787 symbols
- `GLIBCXX_3.4.22`: 69 symbols
- `GLIBCXX_3.4.23`: 6 symbols
- `GLIBCXX_3.4.25`: 1 symbol
- `GLIBCXX_3.4.26`: 361 symbols
- `GLIBCXX_3.4.27`: 6 symbols
- `GLIBCXX_3.4.28`: 4 symbols
- `GLIBCXX_LDBL_3.4`: 184 symbols
- `GLIBCXX_LDBL_3.4.7`: 4 symbols
- `GLIBCXX_LDBL_3.4.10`: 2 symbols

Most entries use `@@`, marking default versions. Some old ABI compatibility aliases use a single `@`, notably duplicate legacy string helper symbols such as `_M_disjunct`, `_M_check_length`, `_M_copy`, `_M_move`, and `_M_assign` that appear with both old and newer version labels. These are part of the compatibility contract and should not be deduplicated without understanding ELF version alias semantics.

## Control Flow

There is no executable control flow in this chunk. The operational flow is external:

1. Configure selects an ABI baseline directory under `config/abi/post/${abi_baseline_pair}`.
2. The testsuite locates this target-specific `baseline_symbols.txt`, with fallback behavior for ABI subdirectories.
3. `extract_symvers` extracts exported symbol versions from the newly built `libstdc++.so` into `current_symbols.txt`.
4. `testsuite_abi_check.cc` is built as `abi_check`.
5. `abi_check --check-verbose current_symbols.txt baseline_symbols.txt` compares the current library against this baseline.

Within the file itself, ordering is a generated sort/order convention over symbol records. The order has semantic value for stable diffs and generated baselines, but it does not encode runtime branching.

## State And Invariants

The chunk is immutable reference state for an ABI contract. Important invariants:

- Each line must retain the `FUNC:<mangled-symbol><version>` grammar expected by ABI tooling.
- The symbol version suffix is part of the data contract, not a comment.
- Both default (`@@`) and non-default (`@`) version bindings are meaningful.
- The baseline is target-specific to `alpha-linux-gnu`; symbol presence and long-double variants can differ from other architectures.
- This range is not a complete file. The full file has 6154 lines, and line 3427 ends inside a contiguous family of `std::__cxx11::basic_string<char>` symbols.
- As generated ABI data, additions, removals, or reordering should normally come from `make new-abi-baseline` on a clean build rather than manual edits.

## Dependencies

Direct consumers and related repository files visible from this chunk's context:

- `sources/gcc/libstdc++-v3/testsuite/libstdc++-abi/abi.exp` locates and downloads the baseline, extracts current symbol versions, builds `abi_check`, and runs the comparison.
- `sources/gcc/libstdc++-v3/testsuite/Makefile.am` and `Makefile.in` define `baseline_symbols`/`new-abi-baseline` targets that generate or refresh baseline files.
- `sources/gcc/libstdc++-v3/acinclude.m4` and generated `configure` compute `baseline_dir` from `config/abi/post/${abi_baseline_pair}`.
- `sources/gcc/libstdc++-v3/doc/xml/manual/build_hacking.xml` documents regenerating `baseline_symbols.txt` from a clean build.
- The actual symbol definitions come from many libstdc++ and libsupc++ implementation units outside this file: exception handling, RTTI, strings, locale, iostreams, filesystem, thread, PMR, and GNU extension sources.

External dependencies are the ELF symbol-versioning model, the Itanium C++ ABI mangling scheme used by GCC, and Alpha GNU/Linux target ABI details.

## Risks And Edge Cases

- Treating this file as source code is misleading; it defines no functions or types. Its purpose is ABI verification data.
- Manual deletion of a symbol can mask an ABI regression by teaching the testsuite to accept a missing export.
- Manual addition of a symbol can create false ABI failures on Alpha if the current build legitimately does not export it.
- Changing `@` to `@@`, or the reverse, changes default-version semantics and can break ABI compatibility even when the mangled name is unchanged.
- Deduplicating apparent duplicates is risky because old and new version aliases may intentionally coexist.
- Copying assumptions from other architecture baselines is risky; this file includes Alpha-specific generated output and long-double symbol-version families.
- The first visible records are transaction clones and not ordinary source declarations; their presence depends on GCC/libstdc++ transaction-memory ABI decisions.
- The chunk boundary splits a `basic_string<char>` overload run. A per-file report must merge later chunks before claiming full string ABI coverage.

## Unresolved Cross-Chunk References

- Lines 3428 and later continue the `std::__cxx11::basic_string<char>` member family with more `replace`, `reserve`, constructor, assignment, and related symbols.
- Later chunks are needed for the rest of the full 6154-line baseline, including additional symbol families not visible here and any `OBJECT` entries if present later.
- Whole-file conclusions about sort order, final version coverage, or complete namespace coverage require the remaining chunks.
- Source-level ownership for each exported symbol is outside this data chunk and must be correlated with libstdc++ implementation files if behavioral changes are being investigated.


### chunk_8c36a77f1c54_0002 lines 3428-6154

# Chunk Research: chunk_8c36a77f1c54_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/alpha-linux-gnu/baseline_symbols.txt`
Line range: 3428-6154

## Scope

This chunk is the final slice of the Alpha GNU/Linux libstdc++ ABI baseline symbol list. It starts in the middle of the `std::__cxx11::basic_string<char>` symbol family and runs through the end of the file. The content is not executable C++ source; it is a declarative ABI inventory consumed by libstdc++ ABI-checking machinery to compare the exported symbols of a built library against the expected baseline for this target.

The visible range contains 2,727 baseline records: 1,185 `FUNC` records followed by 1,542 `OBJECT` records. `FUNC` records occupy lines 3428-4612, and `OBJECT` records occupy lines 4613-6154. Records use two main shapes:

- `FUNC:<symbol>@<version>` or `FUNC:<symbol>@@<version>` for exported functions and default-versioned function symbols.
- `OBJECT:<size>:<symbol>@<version>` or `OBJECT:<size>:<version-node>` for exported data, RTTI, vtables, guard variables, static ids, and version-node records.

## APIs And ABI Surface

The chunk exposes large groups of libstdc++ ABI entries rather than source-level declarations:

- C++11 ABI string symbols under `std::__cxx11::basic_string<char>` and `std::__cxx11::basic_string<wchar_t>`, including mutation, construction, assignment, iterator, replacement, `string_view` adapter, `data`, `npos`, and internal helper symbols. Most are tagged `GLIBCXX_3.4.21`, with later additions such as `GLIBCXX_3.4.23` and `GLIBCXX_3.4.26`.
- C++11 ABI string stream symbols for `basic_stringbuf`, `basic_stringstream`, `basic_istringstream`, and `basic_ostringstream`, for both narrow and wide character specializations.
- Locale facet symbols for `collate`, `messages`, `numpunct`, `time_get`, `money_get`, `money_put`, `moneypunct`, `ctype`, and `codecvt`, including both old ABI `std::` and new ABI `std::__cxx11` forms.
- Long-double Alpha-specific ABI variants under `std::__gnu_cxx_ldbl128`, tagged mainly with `GLIBCXX_LDBL_3.4` and `CXXABI_LDBL_1.3`.
- Runtime support symbols for exceptions, terminate/unexpected/new handlers, exception pointers, `uncaught_exception(s)`, `future_category`, system/generic/iostream categories, red-black tree helpers, stream inserters/extractors, complex I/O, atomics, and math long-double wrappers.
- C++ ABI symbols under `CXXABI_*`, including ABI version nodes, typeinfo/vtable objects for `__cxxabiv1` classes, exception machinery, guard variables, array allocation cookies, dynamic casts, demangling support, and transaction memory symbols.
- Object records for typeinfo names (`_ZTS*`), typeinfo objects (`_ZTI*`), vtables (`_ZTV*`), construction vtables (`_ZTT*`), facet ids, guard variables (`_ZGV*`), `ios_base` statics, stream globals, string statics, and category objects.

The version tags visible in this chunk span `GLIBCXX_3.4` through newer `GLIBCXX_3.4.*` releases, `GLIBCXX_LDBL_*`, `CXXABI_*`, `CXXABI_LDBL_1.3`, and `CXXABI_TM_1`. The dominant tags are `GLIBCXX_3.4` and `GLIBCXX_3.4.21`, reflecting coexistence of the original ABI and the C++11 string ABI.

## Control Flow

There is no in-file control flow. ABI validation control flow is external and likely treats this file as sorted line-oriented data:

1. Build or test tooling extracts the actual dynamic symbol table from a target libstdc++ build.
2. The extracted symbols are normalized into records compatible with this baseline format.
3. The generated record set is compared with this baseline.
4. Missing, extra, or version-shifted records are reported as ABI changes for `alpha-linux-gnu`.

Within the chunk, ordering is semantically important for deterministic diffs and tooling output. The transition from `FUNC` to `OBJECT` records at line 4613 shows the file is grouped by record kind. Object records are further ordered by encoded size and symbol name/version, including zero-sized version-node records before concrete object exports.

## State And Data Effects

This file has no runtime mutable state. Its practical state is the expected ABI contract for the target configuration:

- Each line records a required or accepted exported symbol, optional/default version marker, and for objects a recorded size.
- `@@` marks the default version of a versioned symbol, while single `@` records non-default compatibility versions.
- `OBJECT:<size>:` records bind data-symbol ABI to both symbol version and object size; changing a class layout, RTTI object, vtable, facet id, or global object can surface here.
- Version-node records such as `OBJECT:0:CXXABI_1.3` and `OBJECT:0:GLIBCXX_3.4` preserve the library's version definition surface even when no mangled symbol follows the size field.

The stateful consumers are ABI-check scripts and release processes. A change to this chunk can cause ABI test pass/fail changes even though it does not alter compiled code by itself.

## Dependencies

The chunk depends on conventions and producers outside the visible range:

- GNU symbol versioning syntax and Itanium C++ ABI mangling, including default-version `@@`, compatibility-version `@`, RTTI/typeinfo/vtable naming, thunks, constructors/destructors, and namespace encodings.
- libstdc++ ABI-check infrastructure under the broader `libstdc++-v3/config/abi` and testsuite machinery, which interprets `baseline_symbols.txt`.
- The Alpha GNU/Linux target ABI, especially long-double behavior represented by `GLIBCXX_LDBL_*`, `CXXABI_LDBL_*`, and `__gnu_cxx_ldbl128` symbols.
- The rest of the same baseline file, since earlier lines contain the beginning of this target's symbol inventory and the start of the `std::__cxx11::basic_string<char>` family.
- Source definitions across libstdc++ and libsupc++ that produce these symbols: strings, streams, locale facets, exception runtime, atomics, filesystem-era categories, codecvt implementations, and C++ ABI support.

## Risks And Invariants

- The requested chunk begins mid-family. Lines before 3428 contain preceding `std::__cxx11::basic_string<char>` entries, so analyzing this chunk alone cannot prove the family is complete.
- The file ends at line 6154 in this chunk. There is no later chunk for this file, so any unresolved trailing references are semantic rather than textual.
- Record syntax is compact but fragile. Misclassifying `OBJECT:0:<version>` records as ordinary symbols, or parsing versions only from `@@`, would drop version-node records and compatibility-version records.
- Object sizes are ABI-significant. A size change in vtables, RTTI, facet ids, stream globals, category objects, or static members can indicate a real ABI drift even if the mangled name is unchanged.
- Default-version markers matter. Replacing `@@` with `@`, or moving a symbol between `GLIBCXX_3.4`, `GLIBCXX_3.4.21`, `GLIBCXX_3.4.26`, `CXXABI_*`, or `GLIBCXX_LDBL_*` changes link-time behavior for users.
- The old ABI and new C++11 ABI coexist in the same range. Removing old `std::basic_string`/stream entries while keeping `std::__cxx11` entries, or the reverse, would break compatibility for different `_GLIBCXX_USE_CXX11_ABI` consumers.
- Long-double symbols are target-sensitive. Alpha-specific `ldbl128` entries should not be blindly synchronized with non-Alpha baselines.
- Many entries are generated from binary symbol extraction. Manual edits risk masking real ABI regressions or creating impossible expected symbols unless accompanied by the corresponding library implementation change and ABI review.

## Unresolved Cross-Chunk References

- The start of the `std::__cxx11::basic_string<char>` export family is in the previous chunk, including earlier member functions and constructors before line 3428.
- Earlier chunks contain all initial `FUNC` families that sort before this range; this report cannot determine whole-file ordering or complete symbol counts without them.
- The ABI-checking scripts, extraction commands, and acceptance policy that consume this baseline are outside this file.
- The implementation sources that define these symbols are distributed across libstdc++, libsupc++, locale, stream, string, atomic, exception, and target-specific long-double code outside this chunk.
- The reason for each version introduction, especially later tags such as `GLIBCXX_3.4.26`, `GLIBCXX_3.4.28`, `CXXABI_1.3.12`, and `CXXABI_TM_1`, is not encoded in the baseline and must be resolved from GCC/libstdc++ changelogs or symbol map files.

