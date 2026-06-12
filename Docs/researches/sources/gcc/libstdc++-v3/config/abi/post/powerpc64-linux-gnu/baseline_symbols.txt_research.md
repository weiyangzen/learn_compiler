# Research: sources/gcc/libstdc++-v3/config/abi/post/powerpc64-linux-gnu/baseline_symbols.txt

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_98174a6dd9a2_0001: lines 1-3455
- chunk_d4d96310d0ea_0002: lines 3456-6457

## Synthesized Findings

### chunk_98174a6dd9a2_0001 lines 1-3455

# Chunk Research: chunk_98174a6dd9a2_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/powerpc64-linux-gnu/baseline_symbols.txt`
Line range: 1-3455

## Scope

This chunk is the first 3,455 lines of the PowerPC64 GNU/Linux libstdc++ ABI baseline symbol manifest. It is not C++ implementation code; every visible line is a `FUNC:` record for one exported function symbol and its symbol-version node. The baseline is consumed by libstdc++ ABI checking machinery to compare the symbols produced by a build against the expected exported ABI for this target.

The requested range begins at the start of the file with module-initializer and transactional-memory clone symbols, then proceeds through CXXABI RTTI/exception support, debug-mode/list internals, allocator/filebuf/streambuf/string/locale/filesystem/chrono/thread/pmr APIs, and C++11 ABI namespace variants. The chunk ends in the middle of the `std::__cxx11::moneypunct<wchar_t, true>` constructor/destructor family; the destructors and the following `std::__cxx11::basic_string<char>` block start in the next chunk.

## APIs And Data Defined

- The chunk defines no functions or data structures in the compiler sense. It lists 3,455 exported ABI function entries, all prefixed with `FUNC:`.
- Each entry records a mangled ELF symbol and a version suffix such as `@@GLIBCXX_3.4`, `@@GLIBCXX_3.4.21`, `@@GLIBCXX_3.4.35`, `@@CXXABI_1.3`, or `@@GLIBCXX_LDBL_3.4`.
- `@@` marks the default version of a symbol, while single-`@` compatibility entries also appear for older non-default versions, for example selected `std::string`, `std::wstring`, stream, iterator, and `char_traits` symbols.
- The dominant version nodes in this range are `GLIBCXX_3.4` (1,610 entries), `GLIBCXX_3.4.21` (700), `GLIBCXX_3.4.26` (356), `GLIBCXX_LDBL_3.4` (184), `GLIBCXX_3.4.22` (69), and later additions through `GLIBCXX_3.4.35`.
- Early entries include `initializer for module std`, `initializer for module std.compat`, and transactional-memory clones for `std::exception`, `std::logic_error`, `std::runtime_error`, and derived standard exceptions.
- CXXABI entries cover `__cxxabiv1` type-info destructors and virtual dispatch hooks, `std::type_info`, `std::__exception_ptr::exception_ptr`, `std::nested_exception`, and array-new exception types.
- libstdc++ entries cover old ABI COW `std::string`/`std::wstring` symbols (`Ss` and `SbIw...`), new ABI `std::__cxx11::basic_string`, stringstream/stringbuf accessors, locale facets, filesystem path and iterator operations, chrono timezone APIs, thread and condition-variable support, polymorphic memory resources, and I/O stream internals.

## Control Flow

There is no runtime control flow in this text file. Its practical control flow is in the external ABI validation pipeline:

- A libstdc++ build exports symbols from shared libraries for this target.
- ABI tooling sorts or extracts exported symbols and compares them with this baseline.
- Matching entries confirm that required symbol names and version nodes are still present.
- Missing, renamed, incorrectly versioned, or unexpectedly added symbols become ABI check failures.

Within this chunk, ordering is lexical/symbol-list ordering rather than an execution sequence. Related symbols appear in groups because mangled names sort together: const member functions, constructors/destructors, overloads, old/new ABI variants, and compatibility/default version pairs cluster naturally.

## State And Data Effects

- The file itself is static manifest data and mutates no program state.
- In the build/test system it acts as expected state for the PowerPC64 Linux libstdc++ shared-library ABI.
- A change to any line can alter ABI-test outcomes: removing or changing a symbol can cause a regression report, while adding a symbol to the wrong target baseline can mask an accidental ABI export.
- Symbol-version suffixes encode compatibility state. For example, `GLIBCXX_3.4.21` marks the C++11 ABI transition era for many `std::__cxx11` symbols, `GLIBCXX_3.4.26` covers filesystem/pmr/string-view-era exports, `GLIBCXX_3.4.31` covers chrono timezone database exports, and `GLIBCXX_3.4.35` covers newer additions visible in this baseline.

## Dependencies

- The file belongs to libstdc++'s target-specific ABI baseline set under `libstdc++-v3/config/abi/post/powerpc64-linux-gnu`.
- Consumers are libstdc++ ABI check scripts and Makefile/test harness logic outside this chunk, not direct C++ callers.
- Correct interpretation depends on the platform ABI, mangling scheme, libstdc++ version map files, and the exported symbols from the built PowerPC64 GNU/Linux libstdc++ shared library.
- The mangled names depend on declarations and definitions across libstdc++ and libsupc++ sources, including exception/RTTI support, iostreams, locale facets, filesystem, chrono, thread primitives, debug-mode helpers, old and new string ABIs, and PMR resources.
- Long-double-specific entries use `GLIBCXX_LDBL_*` version nodes, reflecting PowerPC64 long-double ABI handling and associated facet overloads.

## Risks And Invariants

- ABI stability is the main invariant. Existing exported symbols and their version nodes must not be removed or rewritten unless an intentional ABI transition is being made with the corresponding version-map and baseline updates.
- The distinction between default `@@` and compatibility `@` versions is semantically significant. Accidentally changing either marker changes dynamic-linker symbol resolution expectations.
- Old ABI (`std::string` as `Ss`, `std::wstring` as `SbIw...`) and new ABI (`std::__cxx11`) symbols coexist deliberately. Treating duplicates as redundant would break dual-ABI compatibility.
- CXXABI and GLIBCXX namespaces are both present. Moving an exception, RTTI, or `exception_ptr` symbol between version namespaces would be an ABI break even if the demangled C++ name appears equivalent.
- PowerPC64 long-double exports under `GLIBCXX_LDBL_*` are target-sensitive. Porting symbols from another architecture baseline without checking long-double mode could produce false ABI expectations.
- Many symbols are internal-looking implementation details, such as `_M_*` helpers, facet caches, debug iterator bases, and stream buffer hooks, but they are still exported ABI in this baseline.
- The line range stops mid-family at line 3455. The immediately following lines 3456-3458 contain the remaining `std::__cxx11::moneypunct<wchar_t, true>` destructors, so per-family analysis must merge this chunk with the next range.

## Unresolved Cross-Chunk References

- Lines after 3455 continue the `std::__cxx11::moneypunct<wchar_t, true>` group and then begin `std::__cxx11::basic_string<char>` member symbols.
- Later chunks contain the remaining half of this ABI baseline, including additional `std::__cxx11` string, locale, stream, filesystem, regex, exception, typeinfo, vtable, object, and data symbols.
- The corresponding version scripts and generation/checking scripts are outside this chunk, so the exact producer of each baseline entry is not visible here.
- The source implementations that export these symbols are distributed across libstdc++, libsupc++, target configuration, and generated configuration files outside this text range.
- Any final per-file report should reconcile duplicated-looking old/new ABI entries, compatibility/default version pairs, and family splits at chunk boundaries rather than treating this first chunk as a complete ABI inventory.


### chunk_d4d96310d0ea_0002 lines 3456-6457

# Chunk Research: chunk_d4d96310d0ea_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/powerpc64-linux-gnu/baseline_symbols.txt`
Line range: 3456-6457

## Scope and Role

This chunk is the final 3,002-line slice of the PowerPC64 GNU/Linux libstdc++ ABI baseline symbol list. It is not implementation code; it is a declarative export manifest used by libstdc++ ABI checks to compare the symbols produced by a build against an expected baseline for this target.

The visible records split into 1,432 `FUNC` entries followed by 1,570 `OBJECT` entries. Function entries run from line 3456 through line 4887. Object entries begin at line 4888 and continue through the end of the file at line 6457. Each record encodes an exported symbol name and its required symbol version, and object records also encode expected object size.

The slice starts inside the `std::__cxx11::moneypunct<wchar_t, true>` function family and ends at the file tail with vtables for `std::ctype_byname<char>`, `std::ctype<char>`, and `std::num_put` facets.

## Exported API Surface

- `std::__cxx11::basic_string<char>` and `std::__cxx11::basic_string<wchar_t>` dominate the early function block. The chunk lists constructors, destructors, assignment, append/insert/erase/replace/reserve/resize/swap, iterator-returning methods, element access, `data`, `front`, `back`, `push_back`, `pop_back`, and many internal helpers such as `_M_create`, `_M_mutate`, `_M_replace`, `_M_construct`, `_S_copy`, `_S_move`, and allocator hider constructors. These are versioned primarily as `GLIBCXX_3.4.21`, with newer overloads for string view, allocator/move support, default-construction constraints, and allocation helpers tagged through `GLIBCXX_3.4.23`, `.26`, `.29`, `.31`, `.32`, `.34`, and `.35`.
- `std::__cxx11` string stream APIs cover `basic_stringbuf`, `basic_istringstream`, `basic_ostringstream`, and `basic_stringstream` for `char` and `wchar_t`. The chunk exposes buffer transfer helpers, `str` lvalue/rvalue overloads, `view`, `swap`, `setbuf`, `seekoff`, `seekpos`, `overflow`, `pbackfail`, `underflow`, constructors, move assignment, and destructors. These entries show the ABI bridge between the C++11 string ABI and iostream classes.
- Locale facet APIs include both old-ABI `std::` and new-ABI `std::__cxx11` families: `collate`, `messages`, `numpunct`, `moneypunct`, `money_get`, `money_put`, `time_get`, `time_put`, their `*_byname` variants, and `__timepunct`. The line range records constructors, destructors, cache initialization, facet virtual dispatch objects, locale IDs, and guard variables.
- I/O APIs include `std::ios_base`, `std::ios_base::Init`, old and C++11 `ios_base::failure`, `basic_ios<char/wchar_t>`, global stream objects (`cin`, `cout`, `cerr`, `clog` and wide variants), formatted extraction/insertion overloads, manipulators, and legacy `strstream`/`istrstream`/`ostrstream` support.
- Numeric and conversion APIs include `std::from_chars` for `float`, `double`, `long double`, and `__float128`, `std::__convert_to_v` specializations, long-double math wrapper exports such as `acosl`, `atan2l`, `sqrtl`, and `tanl`, and many `std::numeric_limits<T>` data members for scalar, decimal, `char8_t`, `char16_t`, `char32_t`, and floating types.
- C++ runtime/ABI exports include `std::bad_cast`, `std::bad_alloc`, `std::exception`, `std::type_info`, CXXABI version nodes, typeinfo and vtables for `__cxxabiv1` classes, fundamental type RTTI including `_Float*`, decimal, `__float128`, `__int128`, and `decltype(nullptr)`, plus exception/termination hooks such as `std::unexpected`, `std::get_terminate`, and `std::set_terminate`.
- Modern support surfaces appear in smaller groups: `std::__format` formatting helpers and locale encoding conversion, `std::__detail::__wait_until_impl`, `std::pmr::memory_resource` and `std::pmr::monotonic_buffer_resource` vtables/typeinfo, `std::future_category`, `std::__atomic0::atomic_flag`, hash helpers, placeholders, and list node-base helpers.

## Symbol Versions and Object Layout

- The main version domains are `GLIBCXX_*`, `CXXABI_*`, `GLIBCXX_LDBL_*`, `CXXABI_LDBL_*`, and `CXXABI_TM_1`.
- The most common function/object versions visible in this slice are `GLIBCXX_3.4` for the original ABI and long-lived iostream/locale/runtime exports, and `GLIBCXX_3.4.21` for the C++11 ABI namespace and C++11 `ios_base::failure` symbols.
- Newer tags mark incremental ABI additions: examples include `GLIBCXX_3.4.26` for string view and `char8_t`/codecvt-related additions, `GLIBCXX_3.4.28` for `pmr`, `GLIBCXX_3.4.29` for newer stream buffer/string stream constructors and `view`, `GLIBCXX_3.4.31` for replacement cold paths and newer long-double/floating conversions, `GLIBCXX_3.4.34` for newer string construction and format encoding helpers, and `GLIBCXX_3.4.35` for constrained default constructors, format output helpers, and wait support.
- `GLIBCXX_LDBL_3.4`, `GLIBCXX_LDBL_3.4.29`, and `GLIBCXX_LDBL_3.4.31` record PowerPC64 long-double ABI-sensitive exports, notably `__gnu_cxx_ldbl128` facets, `__float128` conversions, and long-double math/function surfaces.
- Object records encode expected object size before the symbol name. Important size classes include 0-byte version-node markers, 1-byte and 4-byte `numeric_limits` constants, 8-byte facet IDs/guard variables/static constants, RTTI name strings of varying sizes, typeinfo objects, VTTs, vtables, and large global stream objects (`std::cin`/`wcin` at 280 bytes and output streams at 272 bytes in this baseline).

## Control Flow

There is no runtime control flow in this chunk. Consumers parse the file as a sorted baseline of ABI records.

The effective processing flow for ABI validation is:

1. Read each `FUNC:<mangled-name>@@<version>` or `OBJECT:<size>:<mangled-name>@@<version>` record.
2. Compare the built libstdc++ export table for this target against the baseline.
3. For functions, require the exported symbol/version pair to match.
4. For objects, require the exported symbol/version pair and size to match.
5. Treat missing, extra, changed-version, or changed-size records as ABI differences unless the test harness has explicit exceptions elsewhere.

Within the file itself, the chunk is organized lexicographically by record text rather than by source module. That ordering causes related C++ APIs to be distributed by mangled names and object sizes. The visible transition from `FUNC` to `OBJECT` at line 4888 is a structural boundary in the generated baseline.

## State Encoded

- Exported member functions and nonmember functions are preserved as ABI state: changing signatures, namespaces, inline/out-of-line decisions, or symbol visibility can add, remove, or retag entries.
- Vtables, VTTs, RTTI objects, typeinfo names, facet IDs, guard variables, locale cache globals, stream globals, and static constants are encoded as data ABI state.
- Object sizes capture target-specific layout decisions for PowerPC64 GNU/Linux, including pointer size, ABI mode, class layout, vtable/VTT layout, and exported global object layout.
- C++11 dual-ABI state is explicit: old `std::basic_string`/stream/facet objects coexist with `std::__cxx11` equivalents, and both sets have independent symbols and version tags.
- Long-double state is explicit through `GLIBCXX_LDBL_*` and `CXXABI_LDBL_*` symbols, reflecting PowerPC64-specific long-double and `__float128` ABI concerns.
- Version-node objects at the start of the object block encode available exported version namespaces, not ordinary data variables.

## Dependencies

- The file depends on the libstdc++ ABI test machinery that generates or compares baseline symbol lists, likely using target library exports, symbol version scripts, and demangling/sorting utilities outside this line range.
- The symbol names depend on Itanium C++ ABI mangling and GNU symbol versioning syntax. CXXABI records depend on the C++ runtime ABI implemented by libsupc++/libstdc++.
- The listed APIs depend on libstdc++ implementation headers and source modules for strings, streams, locales, facets, charconv, format, memory resources, futures, typeinfo, exceptions, atomics, and legacy iostream support.
- The exact object sizes and long-double symbols depend on the `powerpc64-linux-gnu` target ABI, word size, endianness/build configuration, and long-double model selected when this baseline was produced.
- The C++11 ABI namespace and `[abi:cxx11]` surfaces depend on `_GLIBCXX_USE_CXX11_ABI` compatibility policy and symbol-version scripts preserving both old and new ABI exports.

## Risks and Fragile Points

- Manual edits are high risk because this file is a generated ABI contract. A single symbol typo, version-tag change, object-size change, or ordering difference can cause ABI baseline checks to report false regressions or hide real ABI breaks.
- The chunk begins in the middle of a symbol family. Lines 3456-3458 are only the destructor entries for `std::__cxx11::moneypunct<wchar_t, true>`; constructors and initialization helpers are in the previous chunk.
- Function records include many implementation-detail symbols with public ELF visibility, such as `_M_*`, `_S_*`, buffer transfer helpers, thunk symbols, and facet cache/ID objects. Treating them as private during refactoring can still break the exported ABI.
- Data-object records are especially sensitive. Changes to class layout, virtual inheritance layout, RTTI emission, locale facet ID type/layout, or global stream object layout can change exported object sizes while function signatures remain stable.
- PowerPC64 long-double behavior is a target-specific risk. `GLIBCXX_LDBL_*`, `CXXABI_LDBL_*`, `__gnu_cxx_ldbl128`, and `__float128` symbols must remain consistent with the configured long-double ABI.
- The old ABI and new `std::__cxx11` ABI are both present. Removing one side, changing aliases, or altering version-script placement can break applications compiled with different libstdc++ ABI modes.
- Newer version tags in this range (`GLIBCXX_3.4.34`, `GLIBCXX_3.4.35`) indicate recent ABI additions; moving those symbols to older or different version nodes would be an ABI compatibility bug.

## Unresolved Cross-Chunk References

- The source file context before line 3456 contains the start of this chunk's first symbol family and many earlier exported APIs. In particular, `std::__cxx11::moneypunct<wchar_t, true>` construction and initialization entries are immediately above this range.
- The generator, sorting policy, and ABI comparison harness are outside this file slice. This report can infer the baseline contract but not the exact script path or command sequence that produced the symbols.
- Version-script definitions that assign symbols to `GLIBCXX_*`, `GLIBCXX_LDBL_*`, and `CXXABI_*` nodes are outside this chunk.
- Implementation bodies for every listed API are elsewhere in libstdc++ and libsupc++; this chunk only records their exported ABI presence.
- There are no later lines in this source file after 6457. Cross-chunk continuation is backward only, plus external references to the ABI-generation and symbol-versioning machinery.

