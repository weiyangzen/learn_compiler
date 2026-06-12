# Research: sources/gcc/libstdc++-v3/config/abi/post/i386-solaris/baseline_symbols.txt

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_f5478fc9a418_0001: lines 1-3507
- chunk_d3e337e9d575_0002: lines 3508-6054

## Synthesized Findings

### chunk_f5478fc9a418_0001 lines 1-3507

# Chunk Research: chunk_f5478fc9a418_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/i386-solaris/baseline_symbols.txt`
Line range: 1-3507

## Scope

This chunk is the first 3,507 lines of an i386 Solaris libstdc++ ABI baseline file. It is a static symbol inventory, not executable C++ source. Every visible line has the form:

`FUNC:<mangled-symbol>@@<symbol-version>`

The chunk therefore defines exported function-symbol expectations for ABI compatibility checks on this target. It includes no local declarations, loops, branches, data definitions, or runtime bodies. Its control-flow significance comes from how libstdc++ ABI tooling consumes the file: generated or current shared-library symbols are compared against this baseline, and mismatches indicate added, removed, or wrongly versioned exports.

## API Surface

All 3,507 entries in this range are `FUNC` records. No `OBJECT`, `TLS`, weak-object, size, architecture note, or comment records appear in the chunk.

Visible symbol-version families:

- `GLIBCXX_3.4`: 1,579 entries.
- `GLIBCXX_3.4.21`: 947 entries.
- `GLIBCXX_3.4.26`: 369 entries.
- `GLIBCXX_3.4.35`: 53 entries.
- Other `GLIBCXX_3.4.*` versions from `.1` through `.34` appear in smaller groups.
- `CXXABI_1.3` and later `CXXABI_1.3.*` versions appear for C++ ABI, RTTI, exception, and exception-pointer APIs.

Major API groups visible in the chunk:

- Module-related initialization exports at lines 1-2: `initializer for module std` and `initializer for module std.compat`, both versioned `GLIBCXX_3.4.35`.
- Transactional-memory clone exports at lines 3-71 for exception constructors, destructors, and `what()` members. These include `std::exception`, `std::bad_exception`, `std::logic_error`, `std::runtime_error`, and derived standard exception classes, split across `CXXABI_1.3.10` and `GLIBCXX_3.4.22`.
- `__cxxabiv1` RTTI/type-info support at lines 72 onward, including destructors and virtual helper methods for `__class_type_info`, `__si_class_type_info`, `__vmi_class_type_info`, pointer type info, function type info, array type info, enum type info, and pointer-to-member type info.
- `__gnu_debug` safe iterator and safe sequence support, including attach, detach, swap, singularity, comparison, unordered-container, and error-formatting helpers.
- `__gnu_cxx` support APIs, including atomic add/exchange helpers, pool allocator internals, `stdio_sync_filebuf` specializations for `char` and `wchar_t`, verbose terminate handling, free-list helpers, and parallel settings accessors.
- Legacy copy-on-write `std::basic_string`/`std::string`/`std::wstring` APIs, including const accessors, find/compare/substr operations, allocator access, capacity queries, old `_Rep` internals, and newer compatibility additions such as `starts_with`, `ends_with`, and `basic_string_view` conversion exports.
- `std::filesystem` APIs in both non-`__cxx11` and `__cxx11` path/error forms, including path decomposition, directory iterators, recursive-directory iterator state, status/query functions, permissions, copy/rename/remove-like operations, current/temp directory APIs, symlink/hard-link APIs, and `filesystem_error` constructors/destructors/accessors.
- Locale, facet, and formatting APIs, including `moneypunct`, `__timepunct`, `time_get`, `money_get`, codecvt UTF-8/UTF-16/UTF-8-UTF-16 base classes, num/locale support, and `std::__cxx11` locale facet variants.
- I/O and stream APIs, including `basic_filebuf`, `basic_fstream`, `basic_ifstream`, `basic_ofstream`, `basic_iostream`, `basic_istream`, `basic_ostream`, `basic_streambuf`, `basic_stringbuf`, `basic_istringstream`, `basic_ostringstream`, and `basic_stringstream` constructors, destructors, open/close/is_open/rdbuf/str/swap/move-assignment exports.
- Error and exception classes including `std::logic_error`, `std::runtime_error`, `std::bad_weak_ptr`, `std::future_error`, `std::bad_function_call`, `std::bad_typeid`, `std::lock_error`, `std::bad_array_length`, and `std::bad_array_new_length`.
- `std::pmr` memory-resource exports around lines 3074-3080: `memory_resource` destructors and default resource accessors/mutators.
- `std::__cxx11::basic_string<char>` and `std::__cxx11::basic_string<wchar_t>` APIs. The chunk contains const accessors and operations earlier in the range and mutable/constructor groups near the end. Lines 3230-3507 cover part of the mutable/new-ABI string implementation, ending in the middle of the `std::__cxx11::basic_string<wchar_t>` constructor set.

Approximate demangled grouping from sampled and counted entries:

- `std iostreams/streambufs`: about 682 entries.
- Legacy `std::basic_string` family: about 488 entries.
- `std::__cxx11::basic_string`: about 416 entries visible in this chunk.
- `std::filesystem`: about 258 entries.
- `std::__cxx11` locale facets: about 222 entries.
- Standard exceptions/errors: about 157 entries.
- Transaction clones: 69 entries.
- `__gnu_cxx`: 54 entries.
- `__cxxabiv1` RTTI/ABI: 47 entries.
- `__gnu_debug`: 35 entries.
- `std::pmr`: 26 entries.
- Module initializers: 2 entries.

## Control Flow

There is no source-level control flow in this chunk. The file is consumed declaratively by ABI validation tooling.

The effective processing flow is:

1. Read each line as a baseline symbol record.
2. Interpret `FUNC` as the exported symbol kind.
3. Use the mangled name as the link-visible identity.
4. Use the `@@` suffix as the required default symbol version.
5. Compare the current built libstdc++/libsupc++ symbol table for the i386 Solaris target against these records.

Ordering appears grouped lexicographically by mangled name and by ABI namespace patterns rather than by runtime ownership. That ordering is itself important for generated-baseline diffs: broad moves or re-sorts would create noisy changes even if the ABI set were unchanged.

## State

The chunk encodes ABI state, not mutable program state.

Important state represented by the records:

- Export presence: each line asserts that an exported function symbol must be present for this target.
- Symbol kind: all visible entries are functions.
- Default symbol version: the `@@GLIBCXX_*` or `@@CXXABI_*` suffix is part of the ABI contract.
- Dual ABI state: both legacy string/locale/filesystem forms and `std::__cxx11` forms appear. This is central to libstdc++'s old/new ABI coexistence.
- Target state: this file is under `config/abi/post/i386-solaris`, so the symbol set is platform-specific and should not be generalized blindly to other Solaris architectures or non-Solaris targets.

The most sensitive state in this chunk is version assignment. For example, the same high-level library area can contain old `GLIBCXX_3.4` exports, C++11-era `GLIBCXX_3.4.21` exports, filesystem `GLIBCXX_3.4.26` exports, and newer additions such as `GLIBCXX_3.4.35`.

## Dependencies

Direct semantic dependencies visible from symbol names:

- Itanium C++ ABI and libsupc++ exception/RTTI machinery through `CXXABI_*` symbols and `__cxxabiv1`.
- libstdc++ public and implementation namespaces: `std`, `std::__cxx11`, `std::_V2`, `std::filesystem`, `std::pmr`, `__gnu_cxx`, `__gnu_debug`, and `__gnu_parallel`.
- C and POSIX/Solaris runtime interfaces implied by demangled signatures, including `FILE`/`__FILE`, `tm`, file handles, filesystem paths, directory iteration, symlinks, hard links, permissions, timestamps, and low-level file status/error-code plumbing.
- Character and locale infrastructure: `char`, `wchar_t`, `char16_t`, `char32_t`, `__mbstate_t`, locale facets, `codecvt`, `time_get`, `money_get`, and monetary/time punctuation tables.
- Threading/concurrency-related library state through atomics, pool allocator mutex/free-list helpers, `std::condition_variable_any`, shared pointer lock policy symbols, and debug safe-iterator mutex accessors.
- ABI version scripts and symbol-generation machinery outside this file. The chunk only records the post-build expected exports; it does not define how those exports are implemented or selected.

## Risks

- ABI break risk: deleting, renaming, changing kind, or changing version on any line can break existing binaries on i386 Solaris.
- Version drift risk: changing `@@GLIBCXX_*` or `@@CXXABI_*` suffixes is not a cosmetic edit. It changes which version node provides the default symbol.
- Dual-ABI risk: old string exports and `std::__cxx11` exports coexist in the same range. Accidentally collapsing them can break applications built with either ABI mode.
- Platform risk: this baseline is target-specific. Applying findings or changes from this file to other `config/abi/post/*` baselines without comparing target differences can create false ABI failures.
- Generated-file risk: manual edits may be overwritten by ABI baseline regeneration or may mask a real build/export problem.
- Chunk-boundary risk: line 3507 ends inside the `std::__cxx11::basic_string<wchar_t>` constructor exports. Any conclusion about that class's complete exported surface requires the next chunk.
- Internal-symbol risk: many entries are implementation details with public ABI consequences, such as `_M_*`, `_S_*`, `_Rep`, debug iterator internals, and codecvt base internals. They are not safe to treat as private from the ABI baseline's perspective.
- Demangling ambiguity risk: research summaries rely on Itanium demangling. The authoritative data remains the exact mangled spelling and version suffix in this file.

## Unresolved Cross-Chunk References

- The `std::__cxx11::basic_string<wchar_t>` constructor group starts before the chunk boundary and continues after line 3507. The next chunk is needed to see the remaining constructors, destructor/assignment entries, and any subsequent new-ABI string groups.
- This chunk starts at the beginning of the file, so there is no prior chunk dependency for earlier context.
- The full per-file ABI picture requires later chunks for non-function records if any exist after line 3507, remaining string exports, additional locale/algorithm/container exports, object/vtable/typeinfo records, and any symbols beyond the first 3,507 function entries.
- Because this is an ABI baseline, implementation references are external to this file. Source definitions for the listed symbols live throughout libstdc++/libsupc++ sources and are not visible in this chunk.


### chunk_d3e337e9d575_0002 lines 3508-6054

# Chunk Research: chunk_d3e337e9d575_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/i386-solaris/baseline_symbols.txt`  
Line range: 3508-6054

## Scope

This chunk is the final 2,547 lines of the i386 Solaris libstdc++ ABI baseline. It is not executable C++ source; it is a line-oriented symbol manifest used by the libstdc++ ABI checker to validate the exported dynamic-symbol set for this target.

The range starts immediately after the previous chunk, in the middle of the `std::__cxx11::basic_string<wchar_t>` exported-function family, and reaches end of file at line 6054. It contains three record kinds:

- `FUNC:<mangled-symbol>@@<version>` from lines 3508-4600: 1,093 exported function records.
- `OBJECT:<size>:<mangled-symbol-or-version-node>@@<version>` from lines 4601-6052: 1,452 exported object/data/metadata records.
- `TLS:<size>:<mangled-symbol>@@<version>` at lines 6053-6054: 2 exported thread-local records.

The chunk therefore completes the ABI surface that the first chunk began. It adds the remaining function exports plus all object, RTTI, vtable, VTT, facet ID, guard-variable, numeric-limits, version-node, and TLS entries visible in this file.

## APIs And ABI Surface

The visible `FUNC` records cover several high-level API and implementation families:

- The tail of `std::__cxx11::basic_string<wchar_t>`, including constructors, destructor variants, assignment, indexing, append/plus-equals, and internal mutation/allocation helpers continued from earlier lines.
- New-ABI C++11 string stream types under `std::__cxx11`: `basic_stringbuf`, `basic_stringstream`, `basic_istringstream`, and `basic_ostringstream` for both `char` and `wchar_t`. These include constructors, move assignment, `str()` overloads, `swap`, buffer pointer-transfer helpers, `seekoff`, `seekpos`, `overflow`, `underflow`, `pbackfail`, `showmanyc`, and synchronization helpers.
- Locale and facet APIs in `std::__cxx11`, including `collate`, `collate_byname`, `messages`, `messages_byname`, `numpunct`, `numpunct_byname`, `moneypunct`, `moneypunct_byname`, `money_get`, `money_put`, `time_get`, and `time_get_byname`.
- Older-ABI and common `std` locale/stream facets that remain ABI-visible, including `num_get`, `num_put`, `codecvt`, `ios_base::failure`, stream extraction/insertion overloads, complex stream operators, and stream buffer copy helpers.
- General libstdc++ support exports such as list-node and red-black-tree primitives, atomic flag helpers, hashing helpers, `from_chars`/`to_chars` floating-point exports, assertion and throw helpers, category singletons, exception rethrow/current-exception helpers, terminate/unexpected/new-handler APIs, and allocation/deallocation operators.
- C++ ABI runtime exports including `__cxa_*` exception, guard, vector, demangling, pure/deleted virtual, and personality-related symbols.

The `OBJECT` records represent ABI-visible data and metadata rather than callable APIs. Major object families include:

- Zero-sized version-node markers for `GLIBCXX_*`, `CXXABI_*`, `CXXABI_FLOAT128`, and `CXXABI_TM_1` version namespaces.
- `std::numeric_limits<T>` static members for fundamental, character, integer, floating, decimal, `char8_t`, and internal base limit types. These include one-byte boolean properties and four-byte integer-valued constants such as radix, digits, exponent ranges, denorm mode, and rounding style.
- Locale category masks, `ios_base` openmode/seekdir/fmtflag/iostate constants, facet IDs, and guard variables for lazy facet-ID initialization.
- `std::__cxx11::basic_string<char>::npos` and `std::__cxx11::basic_string<wchar_t>::npos`.
- RTTI artifacts: typeinfo objects (`_ZTI...`), typeinfo names (`_ZTS...`), vtables (`_ZTV...`), and construction vtables/VTTs (`_ZTT...`) for C++ ABI classes, libstdc++ exception/error classes, stream classes, string stream classes, locale facets, codecvt bases, PMR memory resources, thread/future state, and fundamental types.
- Typeinfo and typeinfo names for newer scalar types such as `_Float16`, `_Float32`, `_Float64`, `_Float128`, `std::bfloat16_t`, `char8_t`, `char16_t`, and `char32_t`, with relevant `CXXABI_1.3.*` or `CXXABI_FLOAT128` versioning.

The `TLS` records at the end expose `std::__once_call` and `std::__once_callable`, both four-byte thread-local objects versioned `GLIBCXX_3.4.11`.

Symbol versions in this chunk span old and new ABI epochs. The largest groups are `GLIBCXX_3.4` and `GLIBCXX_3.4.21`, with additional records through `GLIBCXX_3.4.35`. C++ ABI records use `CXXABI_1.3` and later `CXXABI_1.3.*` nodes, plus `CXXABI_FLOAT128` and `CXXABI_TM_1`.

## Control Flow

There is no in-file runtime control flow. Names such as constructors, destructors, `overflow`, `underflow`, `_M_*`, `__throw_*`, and `__cxa_*` refer to implementation functions elsewhere in libstdc++ or libsupc++; this baseline only records that those link-visible symbols are expected to exist with exact names, kinds, sizes where applicable, and version tags.

The implied processing flow is external:

1. Build or inspect the i386 Solaris `libstdc++.so` and related C++ ABI exports.
2. Extract current dynamic symbols in the same `FUNC`, `OBJECT`, and `TLS` textual format.
3. Compare the generated current symbol set against this baseline.
4. Report missing, additional, resized, retyped, renamed, or re-versioned symbols as ABI differences unless a deliberate baseline update accompanies an intentional ABI change.

Within this chunk, record order is part of the generated baseline convention. Functions precede objects, objects are grouped with size fields, and the last records are TLS entries. Consumers should treat mangled text plus symbol version as the authoritative key; demangled names are only a research aid.

## State And Invariants

This file stores ABI state for the `i386-solaris` target:

- Export presence: every line asserts that a symbol is expected in the target library export set.
- Symbol kind: function, object, or TLS kind is part of the ABI contract.
- Object size: for `OBJECT` and `TLS` records, the byte size is ABI-significant and target-sensitive.
- Default version binding: all visible records use default-version `@@` suffixes, binding each exported symbol to a `GLIBCXX_*`, `CXXABI_*`, `CXXABI_FLOAT128`, or `CXXABI_TM_1` version node.
- Dual ABI coexistence: old `std::*` stream/facet/string metadata and new `std::__cxx11::*` symbols coexist. They are not interchangeable duplicates.
- Constructor/destructor multiplicity: `C1`, `C2`, `D0`, `D1`, and `D2` symbols can demangle similarly but are distinct ABI entries.
- Metadata visibility: RTTI, vtables, VTTs, facet IDs, guard variables, numeric-limits static data, and `ios_base` constants are all part of the exported ABI surface.

The chunk also shows architecture-specific state. Many object sizes are four or eight bytes on this 32-bit Solaris target; copying these records from another architecture would risk size mismatches even where mangled names overlap.

## Dependencies

This baseline depends on libstdc++'s ABI-check infrastructure and symbol-version configuration rather than on local code in this text file. Relevant external dependencies include:

- The libstdc++ symbol extraction scripts that generate comparable current-symbol files from a built shared library.
- The testsuite ABI checker that parses baseline symbol manifests and reports compatibility differences.
- Version scripts and configure-time symbol-versioning support that assign `GLIBCXX_*`, `CXXABI_*`, `CXXABI_FLOAT128`, and `CXXABI_TM_1` tags.
- libstdc++ and libsupc++ implementation sources for strings, string streams, stream buffers, locale facets, numeric conversion, containers, exceptions, allocation, RTTI, PMR, futures, threads, and C++ ABI runtime support.
- Target ABI details for i386 Solaris: pointer size, object layout, vtable layout, RTTI layout, TLS model, available scalar types, Solaris C runtime integration, and exported symbol policy.

The represented APIs also depend semantically on standard-library contracts for iostreams, locales, strings, memory allocation, exceptions, RTTI, `call_once`, numeric limits, and floating-point character conversion, but those contracts are implemented outside this manifest.

## Risks

- Manual editing is high risk. A one-character mangling typo, wrong size field, wrong record kind, or wrong version suffix can either fail ABI checks or hide a true ABI regression.
- The chunk starts mid-family. Full completeness for `std::__cxx11::basic_string<wchar_t>` requires reading the preceding chunk, because this range begins at constructor entries after earlier wide-string methods.
- Object records are as important as function records. Dropping RTTI, vtables, VTTs, facet IDs, guard variables, `numeric_limits` members, or `ios_base` constants can break ABI even though those entries are not ordinary functions.
- Demangled duplicate-looking entries are frequently distinct ABI symbols. Constructors, destructors, thunks, old/new ABI namespace variants, overloads, and versioned aliases must not be collapsed.
- Object-size fields are target-specific. The same source-level object may have different sizes on non-i386 or non-Solaris baselines.
- Version placement is semantic. Re-versioning a symbol from `GLIBCXX_3.4.21` to a later node, or from a `CXXABI_*` node to another, changes what existing binaries can bind to.
- Newer entries such as `GLIBCXX_3.4.35` default-constructor constraint symbols, floating `to_chars`/`from_chars` helpers, module-related ABI records from the previous chunk, and newer float typeinfo indicate recent ABI additions that need version-script coordination.
- `TLS` entries for once-call support are easy to overlook at end of file. Their kind and thread-local storage semantics are part of the ABI, not ordinary global object state.

## Unresolved Cross-Chunk References

- Lines 1-3507 contain the first half of this same i386 Solaris baseline and are required for a complete per-file report. They include all earlier `FUNC` records, especially the beginning of the `std::__cxx11::basic_string<wchar_t>` family continued here.
- Source implementations for every listed symbol live elsewhere in libstdc++ and libsupc++; this chunk only identifies expected exported ABI surface.
- Version-script definitions and symbol-selection rules are not visible in this file. Confirming why a symbol is assigned a particular `GLIBCXX_*` or `CXXABI_*` version requires reading the relevant version maps and build configuration.
- ABI-check command flow, current-symbol extraction, and comparison diagnostics are outside this line range.
- Because line 6054 is end of file, there is no following chunk needed for trailing records; unresolved context is only backward to the previous chunk and outward to implementation/tooling files.

