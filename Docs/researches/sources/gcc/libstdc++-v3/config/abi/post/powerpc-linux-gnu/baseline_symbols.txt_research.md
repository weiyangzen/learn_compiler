# Research: sources/gcc/libstdc++-v3/config/abi/post/powerpc-linux-gnu/baseline_symbols.txt

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_9b45aef21ada_0001: lines 1-3455
- chunk_8e056685e98f_0002: lines 3456-6399

## Synthesized Findings

### chunk_9b45aef21ada_0001 lines 1-3455

# Chunk Research: chunk_9b45aef21ada_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/powerpc-linux-gnu/baseline_symbols.txt`
Line range: 1-3455

## Scope

This chunk is the first 3,455 lines of the PowerPC GNU/Linux libstdc++ ABI baseline symbol list. It is not C++ source and has no executable statements; it is a generated or maintained ABI contract file consumed by libstdc++ ABI checking infrastructure. Every visible row is a `FUNC:` entry with an Itanium-mangled exported symbol and an ELF symbol-version suffix such as `@@GLIBCXX_3.4`, `@@GLIBCXX_3.4.26`, `@@CXXABI_1.3`, or `@@GLIBCXX_LDBL_3.4`.

The chunk starts at the beginning of the file with C++20 module initializer symbols and transactional-memory clone symbols, then covers CXXABI RTTI/exception support, debug-mode container helpers, string and stream APIs, filesystem APIs, locale facets, long-double I/O variants, iostream and stream buffer operations, polymorphic memory resources, chrono timezone symbols, and the beginning of `std::__cxx11::moneypunct` constructors.

## APIs And Symbols Covered

- All 3,455 visible records are exported function symbols; there are no object, TLS, data, or weak records in this range.
- Lines 1-71 list module initializer and transactional-memory clone symbols, including transaction clones for standard exception constructors, destructors, and `what()` methods.
- Lines 72-101 and later CXXABI entries cover RTTI type-info destructors, dynamic-cast/catch helpers, exception-pointer methods, and array-new exception destructors under `CXXABI_1.3*`.
- Lines 102-125 and 3345-3353 cover `std::_List_node_base`, `std::__norm::_List_node_base`, and debug-mode safe iterator/sequence helpers used by libstdc++ containers.
- Lines 126-181 cover GNU extension and support internals such as parallel settings, atomic add/exchange helpers, pool allocators, stdio-backed file buffers, verbose terminate handling, and free-list management.
- Lines 215-367 list old-ABI `std::basic_string<char>` and `std::basic_string<wchar_t>` const member APIs, including C++20 `starts_with` and `ends_with`, C++17 `basic_string_view` conversions, legacy copy-on-write representation helpers, iterator access, find/compare overloads, and historical dual-version aliases.
- Lines 368-425 and 1964-2165 cover `std::filesystem`, both old path/string ABI forms and `std::filesystem::__cxx11` forms. The visible APIs include path observers, lexical operations, status/query functions, copy/remove/rename/link helpers, directory iterator operations, recursive iterator operations, and `filesystem_error` constructors/destructors.
- Lines 428-523, 1086-1203, 1246-1450, 2178-2247, 2762-3007, and 3419-3455 cover locale, money, time, collate, message, numpunct, and by-name facet APIs for `char` and `wchar_t`, in both classic and `std::__cxx11` string ABIs.
- Lines 585-724 and other `GLIBCXX_LDBL_*` rows cover PowerPC long-double ABI variants under `std::__gnu_cxx_ldbl128`, especially `num_get`, `num_put`, `money_get`, and `money_put` overloads for `__float128`/long double formatting and parsing.
- Lines 1516-1810 and 2532-2648 cover narrow and wide `basic_istream`/`basic_ostream` extraction/insertion, sentry, seeking, getline/read/write, move construction, swap, and long-double insertion/extraction variants.
- Lines 1811-1953 cover old-ABI `std::string` mutating operations, representation helpers, constructors, assignment, replace/insert/append, reserve, and C++17 string-view wrapper helpers.
- Lines 2282-2761 and 2832-3265 cover `__basic_file`, file streams, string streams, string buffers, generic stream buffers, stream iterators, and deprecated `strstream` APIs.
- Lines 3192-3199, 3282-3285, 3295-3297, and 3410-3418 cover concurrency primitives: `condition_variable`, `condition_variable_any`, atomic futex wait/notify helpers, and `std::thread` lifecycle operations.
- Lines 3303-3328 cover C++17 `std::pmr` memory-resource entry points, default resource accessors, and monotonic/synchronized/unsynchronized pool-resource methods.
- Lines 3354-3367 cover `std::chrono` timezone database APIs, clock `now()` functions, and timezone-list iterator operations, including newer `GLIBCXX_3.4.31` and `GLIBCXX_3.4.35` symbols.

## Format And Version State

Each row has the effective schema:

```text
KIND:MANGLED_SYMBOL@@VERSION
KIND:MANGLED_SYMBOL@VERSION
```

`@@` marks the default version for a symbol, while single `@` rows preserve non-default historical versions. This chunk includes paired historical aliases for selected symbols, such as string representation helpers, stream `ignore`, `is_open`, iterator increment, and condition-variable `wait`.

The visible version distribution is dominated by `GLIBCXX_3.4` and `GLIBCXX_3.4.21`, with significant `GLIBCXX_3.4.26` coverage for filesystem, path, PMR, string-view, and C++17-era APIs. It also includes newer `GLIBCXX_3.4.29`, `.30`, `.31`, `.33`, `.34`, and `.35` additions, plus `GLIBCXX_LDBL_*` PowerPC long-double variants and `CXXABI_1.3*` runtime ABI entries.

## Control Flow

There is no runtime control flow in this file range. Its operational role is declarative:

- libstdc++ build/test tooling compares a newly built shared library's exported symbols against this baseline for the `powerpc-linux-gnu` ABI target.
- Symbol names and version tags are sorted/grouped as text, so the "flow" is the scan order used by baseline comparison tools and human reviewers.
- Compatibility semantics come from the ELF dynamic linker and libstdc++ version scripts, not from code in this file. A symbol listed here is expected to remain exported with the listed version for this target.

## State And Data Effects

- The chunk defines no variables and mutates no program state.
- Its state is ABI expectation state: the set of exported libstdc++/libsupc++ function symbols that must be present for this platform baseline.
- Removing or changing a line changes the compatibility contract checked by tests, even though it does not directly change compiled code.
- Adding a symbol here without a matching library export would cause ABI-check failure; removing a legitimate historical symbol could hide an ABI regression.
- Single-`@` and double-`@@` forms encode default-versus-compatibility symbol state and must not be normalized mechanically.

## Dependencies

- The mangled names depend on GCC/libstdc++ implementation namespaces, the Itanium C++ ABI mangling scheme, and target-specific type encodings such as PowerPC `unsigned int` sizes in signatures.
- Version tags depend on libstdc++ and libsupc++ version scripts, including `GLIBCXX_*`, `CXXABI_*`, and `GLIBCXX_LDBL_*` namespaces.
- Filesystem, PMR, chrono timezone, string-view, condition-variable, and C++20 string member rows depend on the corresponding libstdc++ source implementations and exported symbol maps outside this chunk.
- Long-double entries depend on PowerPC long-double ABI configuration; this is why `std::__gnu_cxx_ldbl128` and `GLIBCXX_LDBL_*` symbols appear in this platform-specific baseline.
- ABI tooling outside this file must parse the `FUNC:` prefix, mangled symbol spelling, and version suffix exactly.

## Risks And Invariants

- Text spelling is the primary invariant. A one-character change in a mangled name, namespace component, ABI tag, or version suffix changes the expected ABI.
- The chunk is target-specific. Symbols valid for PowerPC GNU/Linux may be wrong for other architectures, especially long-double and `GLIBCXX_LDBL_*` entries.
- Historical compatibility aliases using single `@` are high risk during automated edits because they look redundant beside default `@@` entries but encode older symbol versions.
- Some symbols expose internal implementation details (`_M_*`, `_Rep`, `__cxx11`, `__gnu_cxx_ldbl128`, `_V2`, `__norm`, debug-mode bases). They are still ABI-relevant once exported.
- The source range ends mid-family at `std::__cxx11::moneypunct<wchar_t, true>` constructors. Any family-level analysis must continue into the next chunk before drawing whole-file conclusions.
- Demangling is useful for review, but the baseline must preserve mangled names exactly; replacing rows with demangled names would make the file unusable.

## Unresolved Cross-Chunk References

- The remainder of `baseline_symbols.txt` after line 3455 is outside this chunk and likely contains the continuation of `std::__cxx11` locale facet symbols, variables/objects, typeinfo/vtables, and additional exported functions.
- The generated source or command that produced this baseline is not visible here; full provenance must be researched in libstdc++ ABI maintenance scripts and target configuration files.
- The corresponding version-script entries that define these symbols are outside this chunk, so this report cannot verify whether each row maps to a specific source object or linker map stanza.
- The ABI check consumer that reads `baseline_symbols.txt` is outside this range; parser details such as allowed sorting, duplicate handling, and demangling behavior must be confirmed elsewhere.
- Cross-target differences cannot be inferred from this chunk alone; comparison with other `config/abi/post/*/baseline_symbols.txt` files is needed to identify which entries are PowerPC-specific.


### chunk_8e056685e98f_0002 lines 3456-6399

# Chunk Research: chunk_8e056685e98f_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/powerpc-linux-gnu/baseline_symbols.txt`  
Line range: 3456-6399

## Scope

This chunk is the second and final slice of the PowerPC GNU/Linux libstdc++ ABI baseline symbol file. It is not executable source code; it is data consumed by libstdc++ ABI checking tools to define the expected exported dynamic symbols, symbol sizes for objects, and symbol-version bindings for this target.

The range starts in the tail of `std::__cxx11::moneypunct<wchar_t, true>` destructor exports, then covers the C++11 ABI string and stringstream symbol surface, many locale/facet and iostream support symbols, long-double and `__float128` support, C++ runtime allocation/exception APIs, and finally the object-symbol section through the last line of the file. The file has exactly 6,399 lines in this checkout, so line 6,399 is the terminal baseline entry.

## Data Format and APIs

- Each function export line uses `FUNC:<mangled-symbol>@@<symbol-version>` or, for a small group of math aliases, an already versioned name such as `FUNC:acosl@GLIBCXX_3.4.3`.
- Each object export line uses `OBJECT:<size>:<mangled-symbol>@@<symbol-version>`, where the numeric field is the expected exported object size in bytes. Version-node sentinel entries use size `0` and no mangled symbol, for example `OBJECT:0:GLIBCXX_3.4.35`.
- The visible range contains 1,432 `FUNC` entries and 1,512 `OBJECT` entries.
- The public ABI described here spans `GLIBCXX_*`, `GLIBCXX_LDBL_*`, `CXXABI_*`, `CXXABI_LDBL_*`, and `CXXABI_TM_1` version namespaces.
- ABI checking depends on exact spelling, ordering, size fields, mangled names, and symbol versions. These lines are the API contract for dynamic linking compatibility on `powerpc-linux-gnu`, not declarations to be compiled.

## Function Symbol Coverage

- Lines 3456-3615 finish `std::__cxx11::moneypunct<wchar_t, true>` and then list the full exported member surface for `std::__cxx11::basic_string<char>`, including internal allocation/lifetime helpers, iterator constructors, `append`, `assign`, `insert`, `replace`, `reserve`, element access, operators, constructors, and destructors.
- Lines 3616 onward mirror the same C++11 `basic_string` surface for `wchar_t`.
- Later C++11 stream-buffer and stringstream exports cover `std::__cxx11::basic_stringbuf`, `basic_stringstream`, `basic_istringstream`, and `basic_ostringstream` for both `char` and `wchar_t`. These include move/string-taking constructors, allocator-aware constructors, `str()` setters/getters, virtual streambuf operations, and destructors.
- The chunk includes many `std::__try_use_facet<T>(std::locale const&)` instantiations for classic and `std::__cxx11` locale facets: `moneypunct`, `collate`, `messages`, `numpunct`, `time_get`, `money_get`, `money_put`, `time_put`, `ctype`, `codecvt`, `num_get`, and `num_put`.
- PowerPC long-double/IEEE-quad related exports appear under `std::__gnu_cxx_ldbl128` and `GLIBCXX_LDBL_*`, including `num_get`, `num_put`, `money_get`, `money_put`, `__try_use_facet` instantiations, `std::__convert_to_v<__float128>`, `std::from_chars`/`to_chars` overloads for `__float128`, and long-double math wrappers.
- Modern additions are represented by newer symbol versions, including C++17/C++20/C++23-era support: `basic_string_view` bridging for C++11 strings, char8_t codecvt/numeric-limit/typeinfo entries, filesystem error typeinfo, PMR resource typeinfo/vtables, floating `to_chars`/`from_chars`, format helpers, wait/notify helpers, `ios_base_library_init`, and `std::__syncbuf_get_mutex`.
- C++ runtime and support functions include aligned `operator new/delete` overloads, `__cxa_*` exception helpers, bad-allocation/exception throw helpers, `std::current_exception`, `std::rethrow_exception`, terminate/unexpected handlers, `std::future_category`, `std::generic_category`, `std::system_category`, `std::iostream_category`, RB-tree helpers, streambuf copy helpers, and concurrency support such as `notify_all_at_thread_exit`.

## Object Symbol Coverage

- The object section begins at line 4888 with version-node sentinel entries for all ABI version namespaces represented by the file.
- Fixed-size data exports include hash prime lists, locale/facet IDs, numeric limits constants, `ios_base` flag constants, `std::future_category`, global stream objects, and other runtime singleton-style data.
- Runtime type metadata entries are extensive: `typeinfo` (`_ZTI*`), typeinfo names (`_ZTS*`), vtables (`_ZTV*`), VTTs (`_ZTT*`), and guard variables (`_ZGV*`) for C++ ABI classes, libstdc++ exceptions, iostream classes, locale facets, `std::__cxx11` stream and locale classes, filesystem errors, PMR resources, codecvt specializations, and primitive type descriptors.
- The chunk records PowerPC pointer-size dependent object sizes, commonly `4`, `8`, `12`, `16`, `20`, `24`, `28`, `32`, `36`, `40`, `44`, `48`, `50`, `52`, `54`, `56`, `58`, `59`, `60`, `64`, `67`, `69`, `70`, `77`, `79`, `81`, and larger table sizes such as `1028`.
- The final entries are wide-stream VTT exports: `_ZTTSt13basic_istreamIwSt11char_traitsIwEE@@GLIBCXX_3.4` and `_ZTTSt13basic_ostreamIwSt11char_traitsIwEE@@GLIBCXX_3.4`.

## Control Flow

There is no runtime control flow in this file. The relevant "flow" is the sorted/grouped ABI inventory consumed by comparison tooling:

1. Function symbols appear first. This chunk starts after earlier chunks have already emitted many function entries.
2. The function section moves through C++11 string and stream families, locale/facet instantiations, general libstdc++ support routines, C++ ABI routines, and math/runtime wrappers.
3. The object section begins at line 4888 and continues to EOF, starting with version-node sentinel objects and then grouping exported object metadata and data symbols by mangled-name order.
4. ABI tests compare an actual built shared library against this expected list. Additions, removals, renames, size changes, or version changes are observable even though no code branches execute here.

## State

- The file encodes target-specific persistent ABI state: which symbols are exported, which symbol version each export belongs to, and expected object sizes for the PowerPC GNU/Linux build.
- C++11 dual-ABI state is prominent. Many entries use the `std::__cxx11` namespace and `GLIBCXX_3.4.21` or later symbol versions, indicating the post-GCC-5 C++11 ABI surface alongside older `std::` facets and streams.
- Long-double ABI state is explicit through `GLIBCXX_LDBL_*` and `CXXABI_LDBL_*` versions. On PowerPC this is especially sensitive because long-double representation and `__float128` compatibility are target ABI concerns.
- Object sizes reflect this target's data model and ABI layout. They must not be generalized to 64-bit PowerPC, x86, or other libstdc++ baseline files.
- Version-node sentinel entries preserve the set of exported version namespaces even when they are not ordinary data objects.

## Dependencies

- Generated and maintained as part of libstdc++ ABI baselines under `libstdc++-v3/config/abi/post/powerpc-linux-gnu`.
- Consumed by libstdc++ ABI checking infrastructure, typically comparing `nm`/symbol-dump output from a built `libstdc++.so` and C++ ABI runtime objects against this checked-in baseline.
- Depends on GNU symbol versioning semantics: `@@` default-version binding, `@` non-default version references for the visible math alias group, and version-node entries.
- Depends on C++ name mangling and ABI conventions for constructors/destructors (`C1`, `C2`, `D0`, `D1`, `D2`), RTTI (`_ZTI`, `_ZTS`), vtables (`_ZTV`), VTTs (`_ZTT`), guard variables (`_ZGV`), and standard-library namespaces.
- Indirectly reflects libstdc++ implementation headers and source files for strings, streams, locales, filesystem, PMR, format, charconv, exceptions, threads, and ABI support, but this chunk does not identify source definitions for each symbol.

## Risks and Fragile Points

- Any edit to a mangled name, version suffix, entry prefix, object size, or ordering can cause ABI-check failures or hide a real ABI break.
- The range starts mid-family: the first visible entries are only the destructors for `std::__cxx11::moneypunct<wchar_t, true>`, while that class's constructors and initialization functions are immediately before the chunk.
- Demangled names are useful for research, but the file itself must remain mangled. Replacing mangled entries with demangled text would destroy the baseline.
- Object sizes are target-specific. Updating them based on a different architecture or word size would corrupt the PowerPC GNU/Linux contract.
- Newer symbol versions such as `GLIBCXX_3.4.31`, `GLIBCXX_3.4.32`, `GLIBCXX_3.4.34`, `GLIBCXX_3.4.35`, `CXXABI_1.3.14`, and `CXXABI_1.3.15` represent recent ABI additions. Removing or back-versioning them would affect binaries built against newer libstdc++ exports.
- The `GLIBCXX_LDBL_*` and `CXXABI_LDBL_*` entries are easy to overlook because they are interleaved with ordinary libstdc++ and CXXABI entries, but they are part of the target ABI surface.
- Some entries are version-node sentinels rather than ordinary symbols. They should not be interpreted as missing names or malformed records.

## Unresolved Cross-Chunk References

- Lines before 3456 contain the beginning of this file's function section, including earlier `std::__cxx11::moneypunct<wchar_t, true>` members and all preceding ABI exports.
- Per-file conclusions need the earlier chunk to describe the complete symbol inventory, total version distribution, and any ordering relationship between pre-3456 functions and this tail section.
- The generating scripts, ABI-check commands, and policy for accepting intentional baseline changes are outside this file range.
- This report cannot map every mangled symbol back to its implementation translation unit; that requires cross-referencing libstdc++ source and build outputs beyond the baseline data file.

