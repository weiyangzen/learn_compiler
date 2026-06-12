# Research: sources/gcc/libstdc++-v3/config/abi/post/m68k-linux-gnu/baseline_symbols.txt

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_6160e3dbdf77_0001: lines 1-3513
- chunk_0d89744df90f_0002: lines 3514-6079

## Synthesized Findings

### chunk_6160e3dbdf77_0001 lines 1-3513

# Chunk Research: chunk_6160e3dbdf77_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/m68k-linux-gnu/baseline_symbols.txt`
Line range: 1-3513

## Chunk Purpose

This chunk is the first 3,513 lines of the m68k GNU/Linux libstdc++ ABI baseline symbol list. It is not executable C++ source; it is a data contract consumed by libstdc++ ABI comparison tooling to decide whether a built `libstdc++.so` for the `m68k-linux-gnu` target still exports the expected symbols at the expected symbol versions.

Every line in this range has the form:

```text
FUNC:<mangled-or-assembler-symbol><version-binding><symbol-version>
```

The chunk contains only function exports: 3,513 `FUNC` entries, with no `OBJECT`, `TLS`, or unversioned records visible in this range. Most entries use the default-version binding `@@`; 27 entries use a non-default compatibility binding `@`, preserving older exported implementations while newer default symbols coexist.

## APIs And ABI Surface

The visible API surface is broad and includes both public standard-library ABI and implementation/runtime support ABI:

- C++20 module initializer symbols for `std` and `std.compat` at `GLIBCXX_3.4.35`.
- Transactional-memory clone symbols for exception constructors/destructors and `what()` methods.
- Core C++ ABI RTTI/typeinfo support under `__cxxabiv1`, including `__class_type_info`, `__si_class_type_info`, `__vmi_class_type_info`, `__pointer_type_info`, `__function_type_info`, and related destructors/catch/upcast/dyncast helpers.
- GNU extension support under `__gnu_cxx`, including atomic add/exchange helpers, pool allocator internals, `stdio_sync_filebuf`, `__verbose_terminate_handler`, and free-list/pool operations.
- Debug-mode container and iterator infrastructure under `__gnu_debug`, including safe iterator attach/detach, sequence swap/revalidation, unordered-container base operations, and new const-qualified compatibility additions at `GLIBCXX_3.4.35`.
- Legacy copy-on-write `std::basic_string` ABI symbols, especially `std::string`/`std::wstring` aliases, including old `GLIBCXX_3.4` exports and later additions such as `starts_with`, `ends_with`, `contains`, `data`, `front/back`, move/initializer-list overloads, and no-argument `reserve`.
- C++11 ABI string symbols under `std::__cxx11::basic_string` for `char` and `wchar_t`, including constructors, assignment, append/insert/replace/erase/reserve, `string_view` conversions, `starts_with`/`ends_with`/`contains`, and internal `_M_*`/`_S_*` helpers.
- I/O stream and stream buffer APIs for `char` and `wchar_t`, including `basic_ifstream`, `basic_ofstream`, string streams, `stdio_sync_filebuf`, and file open/close/is_open/swap/move entry points.
- Locale facets and formatting/parsing APIs, including `collate`, `messages`, `numpunct`, `time_get`, `money_get`, `codecvt_byname`, and related by-name facet constructors/destructors.
- C++17 filesystem exports under `std::filesystem`, including `path`, `directory_entry`, `directory_iterator`, `recursive_directory_iterator`, status/equivalent/copy/remove/current_path/temp_directory_path/permissions/resize_file/read_symlink/create_symlink/hard_link_count, plus dual path ABI variants where visible.
- Miscellaneous standard-library support including `std::chrono`, `std::random_device`, `std::error_category`, `std::logic_error`/`runtime_error` families, list node base helpers, shared-pointer locking helpers, and numeric formatting support.

The version coverage visible in the chunk spans `CXXABI_1.3` through `CXXABI_1.3.17` and `GLIBCXX_3.4` through `GLIBCXX_3.4.35`. The highest-volume visible versions are `GLIBCXX_3.4`, `GLIBCXX_3.4.21`, and `GLIBCXX_3.4.26`, corresponding to the original baseline ABI, the C++11 ABI transition, and C++17 filesystem/string-view era additions.

## Control Flow

There is no runtime control flow in this file. The effective control flow is external:

1. Build or ABI-test tooling enumerates exported dynamic symbols from a target libstdc++ build.
2. The tooling compares symbol kind, mangled name, default/non-default version binding, and symbol-version node against this baseline.
3. Missing symbols, changed version nodes, changed default bindings, or unexpected removals are treated as ABI compatibility failures for this target.

The ordering in this chunk is therefore significant as a stable baseline artifact, even though the individual lines are declarative records rather than instructions.

## State And Data Model

The only state represented here is the expected exported ABI set for `m68k-linux-gnu`.

- Symbol kind: all visible entries are `FUNC`.
- Symbol identity: Itanium C++ ABI mangled names plus a few special assembler-level names, such as module initializer symbols.
- Version binding: `@@` marks the default symbol version; `@` marks an older/non-default compatibility export.
- Version namespace: entries belong to either `GLIBCXX_*` or `CXXABI_*` version nodes.
- Target-specific ABI details: sizes and parameter encodings reflect the m68k target ABI. For example, many `basic_string` size/position parameters are encoded as `j` (`unsigned int`), so blindly comparing this list to a 64-bit target baseline would be wrong.

Because this is a baseline file, small textual edits can represent major ABI changes. A single mangled-name typo, version-node change, or `@`/`@@` binding change can make the ABI checker accept an incompatible library or reject a compatible one.

## Dependencies

This chunk depends on several external contracts:

- GCC/libstdc++ ABI-checking infrastructure under `libstdc++-v3/config/abi`, which interprets `baseline_symbols.txt` records.
- GNU symbol versioning semantics from the linker/dynamic loader, especially the distinction between `@` and `@@`.
- Itanium C++ ABI mangling for C++ names, constructors/destructors, RTTI support, namespaces, template instantiations, and ABI tags such as `B5cxx11`.
- The libstdc++ version script and actual compiled library objects that must produce these exact exports.
- Target ABI conventions for `m68k-linux-gnu`, which affect mangled parameter encodings and the expected symbol set.
- C++ ABI runtime version nodes (`CXXABI_*`) and libstdc++ version nodes (`GLIBCXX_*`) that must remain consistent with other per-target baseline files.

## Risks

- ABI regression risk is high if any listed symbol is removed, renamed, assigned a different version node, or changed from default to non-default version binding.
- The file is large and mechanically generated/curated, so manual edits are error-prone. Duplicated-looking entries are often intentional constructor/destructor variants or default/non-default version aliases.
- Legacy `std::basic_string` and `std::__cxx11::basic_string` symbols coexist in this range. Removing either family would break consumers built against different libstdc++ ABIs.
- The visible `GLIBCXX_3.4.35` additions show that this baseline includes recent ABI surface; older build trees or incomplete backports may fail against it.
- The chunk contains many internal-looking `_M_*` and `_S_*` symbols that are still exported ABI. Treating them as private implementation details during cleanup would be unsafe.
- Cross-target copy/paste is risky because m68k mangling uses target-size-dependent encodings.

## Unresolved Cross-Chunk References

- The source file continues through line 6079. This chunk cannot establish the complete per-file ABI surface by itself.
- Lines 3513-3514 split the `std::__cxx11::basic_string<wchar_t>` `replace` overload family. Line 3513 ends with a `replace(iterator, iterator, wchar_t const*, wchar_t const*)`-style symbol, and line 3514 continues with another `replace` overload. The next chunk must be merged without treating line 3513 as the end of the logical `wstring` section.
- Later chunks are expected to contain the rest of the `std::__cxx11::basic_string<wchar_t>` constructors/destructors/operators and any remaining libstdc++ exports, including possible object/typeinfo/vtable records not visible in this chunk.
- Whole-file conclusions about total symbol counts, complete version-node distribution, and whether all symbol kinds are represented require the remaining chunks.


### chunk_0d89744df90f_0002 lines 3514-6079

# Chunk Research: chunk_0d89744df90f_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/m68k-linux-gnu/baseline_symbols.txt`  
Line range: 3514-6079

## Scope

This chunk is the final 2,566-line slice of the m68k GNU/Linux libstdc++ ABI baseline. It is data, not executable C++ source: each row records an exported symbol kind, optional object size, mangled symbol name, and symbol-version tag. The slice contains 1,129 `FUNC` entries, 1,383 nonzero-sized `OBJECT` entries, and 54 zero-sized `OBJECT:0` version-node marker entries.

The chunk starts in the middle of the C++11 wide-string export family and ends at the physical end of the file. Function entries continue through line 4642; object and version-node entries occupy lines 4643-6079.

## APIs And ABI Surface

The visible API surface is broad libstdc++/libsupc++ ABI, with these dominant groups:

- C++11 ABI string and string-stream exports under `std::__cxx11`, including `basic_string<wchar_t>`, `basic_stringbuf`, `basic_istringstream`, `basic_ostringstream`, and `basic_stringstream`. The opening lines cover wide-string mutation, construction, assignment, `reserve`, `replace`, `push_back`, `pop_back`, `npos`, vtables, RTTI, and stream-buffer transfer helpers.
- Locale and facet exports for both legacy `std::` and C++11 `std::__cxx11` names: `collate`, `messages`, `numpunct`, `moneypunct`, `time_get`, `time_put`, `money_get`, `money_put`, `ctype`, and `codecvt`, including `*_byname` variants, facet `id` objects, guard variables, typeinfo, and vtables.
- I/O stream exports: `ios_base`, `basic_ios`, `basic_istream`, `basic_ostream`, `basic_iostream`, file streams, string streams, stream buffers, `strstream`, standard stream objects (`cin`, `cout`, `cerr`, `clog`, and wide variants), manipulators, `getline`, stream insertion/extraction helpers, and `copy_streambufs`.
- Exception, system, future, thread, and concurrency symbols: throw helpers, exception classes and vtables, `std::error_category`, future state/result base classes, `std::thread::_State`, condition variable notification at thread exit, atomic flag helpers, and `__once_proxy`.
- C++ ABI runtime symbols: `__dynamic_cast`, `__gxx_personality_v0`, `__cxa*` functions, RTTI/typeinfo names for fundamental, pointer, decimal, and floating types, `__cxxabiv1` type-info vtables, construction tables, and VTTs.
- Numeric and formatting support: many `std::numeric_limits<T>` static constants, `to_chars`/`from_chars` floating helpers including float16/bfloat16 variants, and newer `std::__format` helpers.
- Newer library surfaces include filesystem error vtables/typeinfo, `pmr::memory_resource`, `_V2::error_category`, and C++20/23-related codecvt, char8_t, format, and wait/notify helper symbols.

The symbol-version spread includes base `GLIBCXX_3.4`, many `GLIBCXX_3.4.21` C++11 ABI symbols, later additions through `GLIBCXX_3.4.35`, and `CXXABI_1.3` through later CXXABI nodes including `CXXABI_1.3.15` and marker node `CXXABI_1.3.17`.

## Control Flow And Data Ordering

There is no in-file procedural control flow. The effective control flow is in the consumers of this baseline: ABI checking tools read the file as an ordered symbol inventory and compare built library exports against these records.

Within this chunk, ordering is meaningful for humans and diff stability:

- Lines 3514-4642 list function exports. The range begins with the tail of `std::__cxx11::basic_string<wchar_t>` and proceeds through locale/facet functions, stream and exception functions, standard free functions, C++ ABI runtime functions, and atomic helpers.
- Lines 4643-4696 are zero-sized version-node markers such as `OBJECT:0:CXXABI_1.3`, `OBJECT:0:GLIBCXX_3.4`, and later `GLIBCXX_3.4.*` nodes.
- Lines 4697-6079 list exported data objects, including RTTI, typeinfo names, vtables, VTTs, facet IDs, guard variables, standard stream globals, static locale masks, numeric limit constants, and object instances such as `std::future_category`.

The chunk contains both complete symbol families and partial families split across chunk boundaries. The first entry is already a `basic_string<wchar_t>::replace` overload, so earlier wide-string overloads and likely the preceding `basic_string<char>` family are outside this chunk.

## State

The explicit state represented here is ABI state rather than runtime source state:

- Symbol presence and exact exported names are part of the platform ABI contract for `m68k-linux-gnu`.
- `OBJECT:<size>:` rows encode architecture-sensitive object sizes. This is visible in many 4-byte static constants, 8-byte RTTI/facet guard entries, vtables and typeinfo names of various sizes, and standard stream objects around 138-146 bytes.
- Version suffixes such as `@@GLIBCXX_3.4.21` and `@@CXXABI_1.3.14` bind each symbol to the version node clients link against.
- C++11 dual-ABI state is explicit through `std::__cxx11` symbols coexisting with legacy `std::basic_string`, stream, locale, and facet symbols.
- Facet initialization state is represented by facet `id` objects and guard variables, not by executable initialization code in this file.

## Dependencies

This baseline depends on GCC/libstdc++ ABI generation and checking machinery outside the chunk. It is not standalone executable code.

Visible dependencies include:

- Itanium C++ ABI/libsupc++ naming and runtime contracts, shown by `_ZTI*`, `_ZTS*`, `_ZTV*`, `_ZTT*`, `__cxa*`, `__dynamic_cast`, and `__gxx_personality_v0` symbols.
- libstdc++ symbol version maps that define `GLIBCXX_*`, `CXXABI_*`, and `CXXABI_TM_1` version nodes.
- Target ABI properties for m68k GNU/Linux, especially object sizes and exported data layout.
- C and POSIX locale/runtime structures visible through demangled signatures using `__locale_struct`, `__mbstate_t`, and file/stdio stream buffer support.
- Header/library feature sets from multiple C++ standards, including classic iostream/locales, C++11 dual ABI and futures, C++17 filesystem/pmr, C++20 char8_t/format/wait-notify support, and later floating conversion helpers.

## Risks

- Any manual edit to mangled names, object sizes, or version suffixes can create false ABI-check failures or mask a real ABI regression.
- The file is target-specific. Reusing object sizes or stream/global object expectations from another architecture would be unsafe, especially for vtables, standard stream globals, RTTI objects, and facet guards.
- The chunk begins mid-family, so reviewing only this slice can misclassify omissions as intentional. Cross-check with the prior chunk is needed for complete `basic_string` and earlier symbol-family coverage.
- Newer symbols with late version tags (`GLIBCXX_3.4.31`, `GLIBCXX_3.4.34`, `GLIBCXX_3.4.35`, newer `CXXABI_*`) are high-signal ABI additions; accidental removal or retagging would break clients that require those specific nodes.
- Zero-sized `OBJECT:0` lines are version-node records, not normal data objects. Treating them as ordinary object exports would distort reports and tooling.
- Some demangling tools do not understand every newer mangling form in this slice; for example, at least one `basic_string` default-construction constraint symbol remains partially mangled when passed through local `c++filt`. Reports should preserve raw names when precision matters.

## Unresolved Cross-Chunk References

- The opening `std::__cxx11::basic_string<wchar_t>` entries continue from earlier lines. Constructors, append/assign/find/compare, char-specialized string APIs, and possibly prior overload groups are outside this chunk.
- The file-level reason for including or excluding any symbol is defined by surrounding GCC/libstdc++ ABI tooling, scripts, and version maps not present in this slice.
- Function implementations for every exported symbol live elsewhere in libstdc++/libsupc++ sources. This chunk exposes ABI contracts only, so behavior-level control flow must be resolved against implementation files.
- Earlier chunks are needed to identify all complete symbol-family boundaries and to verify whether the full baseline remains sorted according to the expected generator output.

