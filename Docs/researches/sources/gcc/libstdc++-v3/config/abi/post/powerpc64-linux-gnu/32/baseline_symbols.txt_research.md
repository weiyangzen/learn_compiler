# Research: sources/gcc/libstdc++-v3/config/abi/post/powerpc64-linux-gnu/32/baseline_symbols.txt

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_d21139c8139b_0001: lines 1-3455
- chunk_6fd33f250841_0002: lines 3456-6399

## Synthesized Findings

### chunk_d21139c8139b_0001 lines 1-3455

# Chunk Research: chunk_d21139c8139b_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/powerpc64-linux-gnu/32/baseline_symbols.txt`  
Line range: 1-3455

## Scope and Role

This chunk is the first 3,455 lines of the 32-bit PowerPC64 GNU/Linux libstdc++ ABI baseline.  It is not executable source code; it is a generated/maintained ABI contract listing exported dynamic symbols that the libstdc++ testsuite compares against a freshly built library for this target configuration.

Every line in this range is a `FUNC:` record.  There are no `OBJECT:`, `TLS:`, size annotations, comments, or directives in this chunk.  The entries encode mangled C++ symbol names plus ELF symbol-version tags, mostly using default-version `@@` syntax, with a small set of compatibility/non-default `@` entries retained for older ABI spellings.

The chunk covers major early sorted portions of the exported function-symbol namespace: C++ module initializers, transactional-memory exception clones, C++ ABI RTTI helper destructors and query functions, GNU extension/debug helper APIs, classic and C++11 string symbols, filesystem const/member APIs, locale facets, iostream/filebuf/fstream/istream/ostream APIs, futures/threading/system-error pieces, and the opening of the `std::__cxx11::moneypunct` constructor group.  The file continues after line 3455 with the rest of that group and subsequent `std::__cxx11::basic_string` non-const/member symbols.

## Visible APIs and Symbol Families

- Module support: lines 1-2 export initializers for module `std` and `std.compat` at `GLIBCXX_3.4.35`.
- Transactional-memory clones: lines 3-71 expose `_ZGTt...` transaction clone symbols for `std::exception`, `std::bad_exception`, `std::logic_error`, `std::runtime_error`, and derived standard exception constructors/destructors/`what()` methods.  These are split between `CXXABI_1.3.10` and `GLIBCXX_3.4.22`.
- C++ ABI RTTI internals: the `__cxxabiv1` entries include destructors for enum, array, class, pointer, pointer-to-member, function, single-inheritance, virtual-multiple-inheritance, and fundamental type-info classes, plus const virtual helpers such as `__do_catch`, `__do_upcast`, `__do_dyncast`, `__do_find_public_src`, `__is_pointer_p`, and `__is_function_p`.
- GNU implementation namespaces: `__gnu_norm::_List_node_base`, `__gnu_debug::_Safe_iterator_base`, `_Safe_sequence_base`, `_Safe_local_iterator_base`, `_Safe_unordered_container_base`, `__gnu_parallel::_Settings`, and `__gnu_cxx` atomic/pool/filebuf/verbose-terminate/free-list helpers are part of the exported ABI.
- Legacy strings: `std::basic_string` aliases using manglings such as `Ss` and `SbIw...` cover const queries, mutation helpers, representation helpers (`_Rep`), C++20-style `starts_with`/`ends_with`, conversion to `basic_string_view`, and older copy-on-write implementation internals.
- Filesystem: both `std::filesystem` and `std::filesystem::__cxx11` symbols are present for `filesystem_error`, `directory_iterator`, `recursive_directory_iterator`, and `path` query/compare/lexical operations at `GLIBCXX_3.4.26`.
- Locale and facets: large const and constructor/destructor groups cover `moneypunct`, `numpunct`, `time_get`, `time_put`, `messages`, `collate`, `ctype`, `codecvt`, `money_get`, `money_put`, and internal locale caches/facet implementations for `char` and `wchar_t`.
- I/O and streams: the chunk includes `std::strstreambuf`, `basic_filebuf`, `basic_fstream`, `basic_ifstream`, `basic_ofstream`, wide `basic_istream` and `basic_ostream`, stream sentries, extraction/insertion overloads, `rdbuf`, `open`, `close`, `sync`, `seek`, `tell`, `getline`, `ignore`, and move/swap APIs.
- Concurrency and error APIs visible near the later part of the chunk include pieces of `std::system_error`, `std::__future_base`, `std::condition_variable`, `std::mutex`/`timed_mutex`-related APIs, and `std::thread` start/join/detach/hardware-concurrency symbols.
- C++11 ABI namespace: the last section enters `std::__cxx11` locale/string territory, including `std::__cxx11::moneypunct<char, ...>` and `std::__cxx11::moneypunct<wchar_t, ...>` initialization and constructor symbols.

## Versioning and ABI State

- The chunk contains exactly 3,455 `FUNC` entries.
- Dominant version tags in this range are `GLIBCXX_3.4` with 1,584 entries, `GLIBCXX_3.4.21` with 700 entries, `GLIBCXX_3.4.26` with 356 entries, and `GLIBCXX_LDBL_3.4` with 184 entries.
- Newer version tags visible in this chunk include `GLIBCXX_3.4.35` for module initializers, debug const attach/swap variants, and `basic_string::ends_with`; `GLIBCXX_3.4.34`; `GLIBCXX_3.4.33`; `GLIBCXX_3.4.32`; and `CXXABI_1.3.17`.
- `CXXABI_*` tags identify runtime ABI symbols supplied with libstdc++/libsupc++ compatibility, while `GLIBCXX_*` tags identify libstdc++ library ABI levels.  `GLIBCXX_LDBL_*` marks PowerPC long-double related variants and is particularly relevant for this target baseline.
- Default symbol versions are encoded with `@@`.  Compatibility symbols using single `@` occur for older spellings such as selected `basic_string` internals, stream `ignore`, `char_traits::eq`, `condition_variable::wait`, and `istreambuf_iterator::operator++`.  These single-`@` lines are important because they are intentionally not the default binding but remain part of the ABI contract.

## Control Flow and Generation Semantics

There is no runtime control flow inside the file.  Its control role is external:

- During libstdc++ ABI checks, the build/test machinery extracts exported symbols from the target library, normalizes them into baseline-record format, and compares the result to this file.
- Each line acts as an expected exported function symbol.  Missing lines indicate ABI removals or target/configuration mismatches; unexpected extra lines indicate newly exported ABI or ordering/filtering differences.
- Ordering matters for review and reproducibility.  The chunk is sorted by mangled name rather than by demangled API category, which is why related demangled APIs can be separated and why the line 3455 boundary cuts through a class-family group.
- The ABI checker interprets `FUNC:` as function-symbol class and the trailing version annotation as part of the expected exported symbol identity.  Changing either the mangled name or the version tag changes the ABI baseline.

## State and Data Model

- The only persistent state represented here is the target's expected dynamic function-symbol inventory.
- Each record has three logical fields: symbol kind (`FUNC`), mangled symbol name, and version binding (`@VERSION` or `@@VERSION`).
- C++ ABI state is encoded structurally in the mangled names: namespace, class template arguments, const/ref qualifiers, constructors/destructors, overload parameter types, transaction clone prefixes, and implementation-private helper names.
- Target state is encoded by this path: `powerpc64-linux-gnu/32` means this baseline is for the 32-bit multilib variant under a PowerPC64 GNU/Linux target, not the generic libstdc++ ABI and not necessarily the 64-bit PowerPC64 baseline.
- Historical ABI state is preserved by coexisting old and new forms, for example classic `std::basic_string`/`std::string` symbols beside `std::__cxx11::*` symbols, and default `@@` bindings beside compatibility `@` bindings.

## Dependencies

- ELF symbol versioning is a hard dependency: consumers must preserve the distinction between `@` and `@@` and must not strip version suffixes during comparison.
- It depends on GCC/libstdc++ mangling conventions, including Itanium C++ ABI mangling, GNU transaction clone prefixes, constructor/destructor encodings (`C1`, `C2`, `D0`, `D1`, `D2`), and template substitution spellings.
- It depends on libstdc++ ABI version maps that assign exported functions to `GLIBCXX_*`, `GLIBCXX_LDBL_*`, and `CXXABI_*` nodes.
- It depends on target configuration choices: PowerPC 32-bit ABI, GNU/Linux libc interfaces such as `_IO_FILE` and `__locale_struct`, wchar_t size/ABI, long-double ABI handling, threading support, filesystem support, and configured symbol visibility.
- Tooling dependencies are external to this chunk: symbol extraction, demangling, sorting, baseline comparison, and testsuite reporting live elsewhere in the libstdc++ build/test infrastructure.

## Risks and Fragile Points

- Editing this file by hand is high risk.  The entries are not declarations; they are ABI observations.  Removing, reordering, or retagging a symbol can hide an ABI regression or create false ABI-check failures.
- The line range includes implementation-private names such as `_M_*`, `_Rep`, debug-mode bases, locale caches, and `__cxxabiv1` internals.  Even though these are private-looking, they are exported and therefore part of the ABI contract.
- Single-`@` compatibility entries are easy to mishandle with simple parsers that split only on `@@`.  They must remain distinct from default-version entries.
- Demangling can collapse distinct ABI names into visually similar declarations, especially constructors/destructors, old/new string ABI variants, transaction clones, and overloads differing only by allocator/string namespace or integral width.  The mangled spelling is the authoritative identity.
- The file is target-specific.  Copying symbol expectations between `powerpc64-linux-gnu/32`, other PowerPC multilibs, or non-PowerPC targets can produce incorrect long-double, wchar_t, filesystem, and threading ABI expectations.
- The chunk boundary at line 3455 splits a coherent symbol family.  A reader looking only at this chunk will see `std::__cxx11::moneypunct<wchar_t, true>` initialization and constructors but not its destructors, which begin at line 3456.
- New C++ standard library features appear under older library namespaces and newer symbol versions.  For example, `basic_string::ends_with` appears in both classic and `std::__cxx11` string families with `GLIBCXX_3.4.35`; treating version tags as a simple C++ standard proxy would be misleading.

## Unresolved Cross-Chunk References

- Lines 3456-3458 continue the immediately preceding `std::__cxx11::moneypunct<wchar_t, true>` group with destructor variants.  This report's range stops before those entries.
- Lines 3459 onward begin `std::__cxx11::basic_string<char, ...>` non-const/internal symbols such as `_M_destroy`, `_M_dispose`, `_M_replace`, and `_S_compare`; those are outside this chunk but are direct continuations of the C++11 string ABI families already visible here.
- Object data symbols, vtables, typeinfo objects, exception globals, and any non-`FUNC` records are not visible in this chunk.  Later chunks of the same file are required to document them if present.
- The actual version-script definitions, symbol extraction rules, and ABI comparison code are not in this file.  They must be researched in libstdc++ build/test infrastructure chunks to explain how this baseline is produced and consumed.
- Source implementations for the listed APIs are spread across libstdc++ and libsupc++ sources.  This chunk identifies exported ABI surface only; it does not show function bodies, inline/out-of-line selection logic, or conditional compilation that caused each symbol to be emitted.


### chunk_6fd33f250841_0002 lines 3456-6399

# Chunk Research: chunk_6fd33f250841_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/powerpc64-linux-gnu/32/baseline_symbols.txt`
Line range: 3456-6399

## Scope

This chunk is part of a generated libstdc++ ABI baseline for the 32-bit multilib of the `powerpc64-linux-gnu` target. It is not executable source code. Each line records an exported function or object symbol, its ABI-visible size for object rows, and the symbol version node that the ABI checker expects from a matching `libstdc++.so`/`libsupc++.so` build.

The requested range contains 2,944 symbol rows: 1,432 `FUNC` entries and 1,512 `OBJECT` entries. It starts in the tail of `std::__cxx11::moneypunct<wchar_t, true>` destructor exports, then covers large blocks of `std::__cxx11::basic_string`, locale facets, string streams, classic `std::` locale/IO symbols, C++ ABI runtime functions, allocator/new/delete entry points, math long-double compatibility exports, and finally many typeinfo/vtable/static-data object rows.

## APIs And ABI Surface

- `FUNC:<mangled>@@<version>` rows define exported function symbols that must remain available at the named version. A few compatibility rows use single `@` version syntax, such as several long-double math aliases.
- `OBJECT:<size>:<mangled>@@<version>` rows define exported data symbols and their ABI-visible size. The size field matters for data layout compatibility on this 32-bit ABI.
- The dominant versions in this range are `GLIBCXX_3.4` and `GLIBCXX_3.4.21`; newer additions visible here reach `GLIBCXX_3.4.35`. C++ ABI exports include `CXXABI_1.3` through later version nodes, `CXXABI_TM_1`, and long-double-specific `CXXABI_LDBL_1.3`/`GLIBCXX_LDBL_*` nodes.
- The first major API family is the C++11 ABI namespace `std::__cxx11`: `basic_string<char>` and `basic_string<wchar_t>` constructors, destructors, assignment, append/insert/replace/erase, iterator overloads, allocator helpers, internal mutation/allocation helpers, `string_view` bridge helpers, `data()`, `reserve()`, and newer default-construction or construction helper symbols.
- Locale and iostream API families include `std::__cxx11` and classic `std::` collate, messages, numpunct, time_get, money_get, money_put, moneypunct, `basic_stringbuf`, `basic_stringstream`, `basic_istringstream`, and `basic_ostringstream` for both narrow and wide character types.
- Runtime/support APIs include `std::ios_base`, `std::basic_ios`, exception classes, `std::to_chars`/`std::from_chars` floating overloads, formatting helpers, wait/notify helpers, red-black tree/list internals, stream insertion/extraction helpers, facet access helpers, `std::getline`, allocation/deallocation operators, `__cxa_*` exception and RTTI runtime functions, and `__gxx_personality_v0`.
- Object rows include version-node markers, typeinfo names (`_ZTS*`), typeinfo objects (`_ZTI*`), vtables (`_ZTV*`), VTTs (`_ZTT*`), guard variables (`_ZGV*`), standard stream objects, locale/facet IDs, `numeric_limits` static constants, placeholders, lock tag objects, ctype masks, and old/new string ABI static members.

## Control Flow

There is no runtime control flow in this chunk. Its operational role is declarative:

- ABI generation or update tooling emits one sorted row per exported symbol.
- libstdc++ ABI checking tools compare the built shared library's exported symbol set against this baseline.
- A missing row, added row, changed version tag, or changed object size is interpreted as an ABI difference for this target/multilib.

Within the text itself, the only "flow" is the sorted progression through mangled symbol names. The chunk transitions from `std::__cxx11` function exports, to `std::` function exports, to global/operator/CXXABI functions, then to `OBJECT` rows. The final visible line is still inside the object-symbol region, so later chunks continue the baseline.

## State And Data Effects

- The file does not mutate program state. It encodes expected ABI state for this target.
- `OBJECT` rows represent externally visible data state that clients may link against, including standard streams (`cin`, `cout`, `cerr`, wide stream variants), locale category constants, facet IDs, typeinfo/vtables, guard variables for facet IDs, and static numeric limit constants.
- `FUNC` rows represent callable ABI entry points. Many are inline-adjacent or implementation-detail functions, but once exported and versioned they become part of the compatibility surface.
- The C++11 dual ABI is visible: `std::__cxx11::basic_string` and related locale/stream symbols coexist with classic `std::basic_string`/`std::string` symbols at older `GLIBCXX_3.4` versions.
- Long-double ABI state is visible through `GLIBCXX_LDBL_*` and `CXXABI_LDBL_1.3` rows for `long double`/IBM or target-specific extended precision paths.

## Dependencies

- The baseline depends on the powerpc64-linux-gnu 32-bit ABI: manglings, object sizes, vtable sizes, thunk names, and long-double symbol versions are target- and multilib-sensitive.
- The symbol names depend on libstdc++ implementation namespaces and dual ABI policy, especially `std::__cxx11`, `std::__detail`, `std::__format`, `std::__atomic0`, `std::__cxx1998`, and `std::__gnu_cxx_ldbl128`.
- The `CXXABI_*` rows depend on libsupc++/Itanium C++ ABI runtime conventions: exception allocation/throw/catch helpers, RTTI layout, guard variables, array construction helpers, dynamic cast, and personality routines.
- ABI checker consumers depend on this exact text format: `FUNC` or `OBJECT`, colon-separated fields, mangled symbol spelling, object size, and symbol version suffix.
- Demangling is not part of the file, but understanding the surface requires Itanium C++ ABI demangling for names such as `_ZTI*`, `_ZTV*`, `_ZTS*`, `_ZTT*`, and virtual thunk symbols.

## Risks And Invariants

- Any removal, spelling change, version-node change, or object-size change in this baseline can mask or introduce ABI checker failures for the 32-bit PowerPC64 libstdc++ build.
- Object sizes are high-risk on this multilib. Rows such as typeinfo, vtables, VTTs, standard streams, and static data have sizes tuned to the 32-bit ABI; copying values from a 64-bit baseline would be wrong.
- C++11 dual ABI symbols must remain separated from classic ABI symbols. Moving `std::__cxx11` symbols to old version nodes, or vice versa, would misrepresent binary compatibility.
- Newer version tags such as `GLIBCXX_3.4.31`, `GLIBCXX_3.4.34`, and `GLIBCXX_3.4.35` coexist with old `GLIBCXX_3.4` exports. Sorting or regeneration tools must preserve the versioned symbol identity rather than collapsing overloads by demangled name.
- Thunk symbols and vtables are compiler-layout artifacts. They are easy to misread as duplicates, but many represent distinct entry points required by multiple inheritance, virtual bases, or ABI vtable layout.
- The `OBJECT:0:<version>` rows are version-node markers, not ordinary C++ objects. Treating them like zero-sized data symbols in analysis or validation could produce false findings.

## Unresolved Cross-Chunk References

- The previous chunk contains earlier baseline rows and the start of the `std::__cxx11::moneypunct` family that this chunk continues.
- Later chunks continue the object-symbol section after the final visible fundamental typeinfo row.
- The file header, generation command, and any target-specific comments are outside this range.
- The ABI checker scripts and symbol extraction rules that consume this baseline are elsewhere under libstdc++'s ABI test/config infrastructure.
- Source definitions for the exported functions and data are spread across libstdc++ and libsupc++ implementation files, not present in this baseline chunk.

