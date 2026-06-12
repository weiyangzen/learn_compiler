# Research: sources/gcc/libstdc++-v3/config/abi/post/ia64-linux-gnu/baseline_symbols.txt

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_6b4ab67635ce_0001: lines 1-3513
- chunk_713c12437f03_0002: lines 3514-6154

## Synthesized Findings

### chunk_6b4ab67635ce_0001 lines 1-3513

# Chunk Research: chunk_6b4ab67635ce_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/ia64-linux-gnu/baseline_symbols.txt`
Line range: 1-3513

## Purpose And Format

This chunk is the first 3513 lines of the IA-64 GNU/Linux libstdc++ post-baseline ABI symbol list. It is data consumed by the libstdc++ testsuite ABI checker, not executable C++ source. Every visible entry in this range is a `FUNC:` record naming one exported function symbol and its symbol version. There are no `OBJECT:` or `TLS:` records in this chunk.

The records use Itanium C++ ABI mangled names followed by ELF symbol-version annotations. Most entries use default-version syntax with `@@`, while 27 visible entries use non-default single-`@` aliases. The chunk therefore preserves both the symbol identity and whether a version is the default implementation selected by linkers.

## Visible API Surface

The range contains 3513 function exports: 3430 under `GLIBCXX_*` versions, 83 under `CXXABI_*` versions, and no data-object exports. Version coverage visible in this chunk spans old baseline versions such as `GLIBCXX_3.4` through current additions up to `GLIBCXX_3.4.35`, plus `CXXABI_1.3` through `CXXABI_1.3.17`. The largest visible groups are `GLIBCXX_3.4` with 1584 entries, `GLIBCXX_3.4.21` with 919 entries, and `GLIBCXX_3.4.26` with 368 entries.

The beginning of the chunk exposes module and transactional-memory related entries, including `std` and `std.compat` module initializers at `GLIBCXX_3.4.35`, transaction clones for standard exceptions, and `CXXABI_1.3.10` transaction clones for `std::exception` and `std::bad_exception` methods. It then lists C++ ABI RTTI support destructors for `__cxxabiv1` type-info classes, including array, enum, class, pointer, function, single-inheritance, virtual-multiple-inheritance, fundamental, pointer-to-member, and related type-info categories.

The chunk includes GNU extension and debug-mode helper exports: `__gnu_norm::_List_node_base`, `__gnu_debug::_Safe_iterator_base`, `_Safe_sequence_base`, `_Safe_local_iterator_base`, `_Safe_unordered_container_base`, `__gnu_parallel::_Settings`, `__gnu_cxx` atomic operations, pool allocation helpers, `stdio_sync_filebuf`, and multiple `stdio_filebuf` specializations.

Large standard-library groups visible here include stream buffer and iostream APIs, file streams, string streams, `ios_base` callbacks and storage helpers, locale facet construction/destruction/use functions, character conversion facets, messages and money facets, `std::future_error`, `std::random_device`, `std::condition_variable`, `std::filesystem` path/error/directory APIs, shared-pointer internals used by filesystem iterators, old ABI `std::basic_string` and `std::basic_string<wchar_t>` exports, and new ABI `std::__cxx11::basic_string<char>` and `std::__cxx11::basic_string<wchar_t>` exports.

The line-range endpoint lands inside the new-ABI wide-string block. Lines 3300-3513 are `std::__cxx11::basic_string<wchar_t, std::char_traits<wchar_t>, std::allocator<wchar_t> >` member and helper functions, ending at a `replace` overload. The rest of that overload family continues after this chunk.

## Control Flow And Consumers

This file has no internal control flow. Its operational role comes from the libstdc++ ABI test flow. Configure exports `baseline_dir` as `config/abi/post/${abi_baseline_pair}` and passes the ABI-specific baseline location to the testsuite. The testsuite `baseline_symbols` target checks that `${baseline_dir}/${baseline_subdir}/baseline_symbols.txt` exists, and `new-abi-baseline` can regenerate it by running `scripts/extract_symvers` against `../src/.libs/libstdc++.so`.

During `make check-abi`, `testsuite/libstdc++-abi/abi.exp` selects the baseline file, extracts current symbols from the built `libstdc++.so` into `current_symbols.txt`, builds `testsuite_abi_check.cc`, downloads both symbol lists, and runs `abi_check --check-verbose current_symbols.txt baseline_symbols.txt`. This chunk contributes the expected IA-64 exported function set used by that comparison.

## State And Invariants

The important state encoded here is the stable public ABI of libstdc++ for `ia64-linux-gnu`. Each line is an expected exported function plus version binding. Ordering appears grouped mostly by mangled name/category rather than by source file, and the baseline checker depends on exact symbol presence, spelling, symbol kind, and version annotation.

The range preserves dual ABI state for strings: older `std::basic_string` manglings such as `_ZNSs...` and newer `std::__cxx11::basic_string...` manglings both appear. It also preserves compatibility aliases where an older non-default version is still exported beside a newer default version, for example several string internals, stream `is_open` and `ignore` overloads, `char_traits::eq`, `condition_variable::wait`, and `istreambuf_iterator::operator++`.

## Dependencies

The file depends structurally on the output format produced by `sources/gcc/libstdc++-v3/scripts/extract_symvers` and semantically on ELF symbol versioning. Symbol names are Itanium C++ ABI manglings, so interpretation depends on the C++ ABI demangler and libstdc++ naming conventions. The baseline path is selected by libstdc++ configure logic through `abi_baseline_pair` and optional multilib `baseline_subdir_switch`.

The exported APIs represented here depend on many libstdc++ implementation areas: libsupc++ C++ ABI runtime, exception classes, debug containers, parallel mode settings, GNU extension file buffers and allocators, iostreams, locale and facets, threading primitives, filesystem, random-device support, and both old and new string ABIs.

## Risks

Because this is an ABI contract file, accidental edits are high risk even though the file is plain text. Removing a line can make an intentionally preserved export look like an ABI regression. Adding a line with the wrong version can bless an unintended export. Changing `@` to `@@` or the reverse can alter default-version semantics. Re-sorting without preserving exact content can also obscure meaningful compatibility aliases.

The chunk is architecture-specific. IA-64 may expose or omit symbols differently from other libstdc++ baselines, so cross-architecture normalization would be unsafe unless driven by generated symbol evidence. The file is also generated-like but committed; manual edits should be validated with `make check-abi` or by regenerating with `new-abi-baseline` for the same target.

## Unresolved Cross-Chunk References

The file continues through line 6154, so this chunk only covers the first part of the baseline. The new-ABI wide-string overload group that starts before line 3513 continues into the next chunk, and later chunks are expected to contain additional `FUNC`, `OBJECT`, and possibly `TLS` records not visible here.

Whole-file conclusions about total symbol counts, all object exports, all TLS exports, and whether every overload family is complete require later chunks. The per-file merged report should reconcile this chunk with following ranges before describing the full IA-64 libstdc++ ABI baseline.


### chunk_713c12437f03_0002 lines 3514-6154

# Chunk Research: chunk_713c12437f03_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/ia64-linux-gnu/baseline_symbols.txt`
Line range: 3514-6154

## Scope Summary

This chunk covers the final 2641 lines of the IA-64 GNU/Linux libstdc++ ABI baseline symbol list. The file is not executable source; it is a line-oriented ABI manifest used by libstdc++ ABI checking to compare the exported symbol set of a built library against a known-good baseline for this target.

The chunk begins in the middle of the `std::__cxx11::basic_string<wchar_t>` exported function family and continues through the end of the file. It contains 1133 `FUNC` entries and 1508 `OBJECT` entries. The visible exports span libstdc++ namespaces, the C++ ABI namespace, C++11 ABI-tagged string/locale/I/O symbols, older pre-C++11 ABI symbols, exception support, locale facets, stream classes, numeric limit constants, RTTI objects, vtables, VTT tables, and standard stream globals.

## Data Format and ABI Contract

Each row has one of these forms:

- `FUNC:<mangled-name>@@<version>`
- `OBJECT:<size>:<mangled-name>@@<version>`

The `FUNC` rows record exported callable symbols. The `OBJECT` rows record exported data symbols plus an expected object size before the mangled name. Symbol versions include `GLIBCXX_*`, `CXXABI_*`, `CXXABI_FLOAT128`, and `CXXABI_TM_1`. These versions are part of the ABI contract; changing a version tag, dropping an entry, changing an object size, or renaming a symbol affects compatibility checks even when C++ source declarations look equivalent.

The most common visible versions are:

- `GLIBCXX_3.4`: 1275 entries, mostly older libstdc++ ABI symbols and many object/RTTI/vtable entries.
- `GLIBCXX_3.4.21`: 639 entries, primarily C++11 ABI-tagged `std::__cxx11` string, stringstream, locale facet, and related exports.
- `CXXABI_1.3`: 161 entries, core C++ ABI RTTI/typeinfo symbols.
- Newer libstdc++ versions in this range include `GLIBCXX_3.4.26`, `GLIBCXX_3.4.28`, `GLIBCXX_3.4.29`, `GLIBCXX_3.4.30`, `GLIBCXX_3.4.31`, `GLIBCXX_3.4.32`, `GLIBCXX_3.4.34`, and `GLIBCXX_3.4.35`.

## Exported API Surface

The first visible block completes `std::__cxx11::basic_string<wchar_t, char_traits<wchar_t>, allocator<wchar_t>>` exports. It includes `replace` overloads, `reserve`, `_M_erase`, `_M_append`, `_M_assign`, `_M_create`, `_M_length`, `_M_mutate`, `_S_assign`, `push_back`, constructors, destructors, assignment operators, indexing, and append operators. Most are versioned `GLIBCXX_3.4.21`, with later additions such as no-argument `reserve()` at `GLIBCXX_3.4.29`, string-view wrapper constructors at `GLIBCXX_3.4.26`, substring-with-allocator constructors at `GLIBCXX_3.4.23`, and default-construction constraint symbols at `GLIBCXX_3.4.35`.

The next large API groups are C++11 ABI-tagged locale and string stream exports:

- `std::__cxx11::collate_byname`, `messages_byname`, `numpunct_byname`, `time_get_byname`, and `moneypunct_byname` constructors/destructors for `char` and `wchar_t`.
- `std::__cxx11::basic_stringbuf`, `basic_istringstream`, `basic_ostringstream`, and `basic_stringstream` for `char` and `wchar_t`, including constructors, move constructors, allocator-aware forms, `str` overloads, `swap`, `setbuf`, `seekoff`, `seekpos`, `overflow`, `underflow`, and internal buffer-pointer transfer helpers.
- C++11 ABI-tagged locale facets such as `collate`, `messages`, `numpunct`, `money_get`, `money_put`, `time_get`, and `moneypunct`, plus their `has_facet`, `use_facet`, and `__try_use_facet` instantiations.

The middle of the chunk exposes core libstdc++ runtime and I/O APIs:

- `std::ios_base` initialization, callbacks, `xalloc`, `sync_with_stdio`, move/swap helpers, `failure` constructors/destructors for both old and C++11 ABI forms, and `ios_base_library_init`.
- `std::basic_ios<char>` and `std::basic_ios<wchar_t>` state-management functions such as `clear`, `setstate`, `exceptions`, `imbue`, `copyfmt`, `fill`, `tie`, `rdbuf`, `init`, move, swap, and `set_rdbuf`.
- Stream helpers and manipulators including `ws`, `endl`, `ends`, `flush`, `getline`, stream insertion/extraction operators, `__ostream_insert`, `__istream_extract`, and streambuf copy helpers.
- File, string, iostream, and strstream destructor thunks and VTT/vtable-related entries, including IA-64-specific adjustment thunk symbols such as `_ZThn16_...` and virtual thunk symbols such as `_ZTv0_n24_...`.

The chunk also includes library utility and runtime functions:

- Exception and error helpers: `__throw_bad_alloc`, `__throw_bad_cast`, `__throw_bad_typeid`, `__throw_logic_error`, `__throw_range_error`, `__throw_runtime_error`, `__throw_ios_failure`, `__throw_future_error`, `__throw_bad_array_new_length`, `__throw_bad_function_call`, `terminate`, `unexpected`, `set_*_handler`, and `get_*_handler`.
- Error category and exception pointer functions: `generic_category`, `system_category`, `iostream_category`, `future_category`, `current_exception`, and `rethrow_exception`.
- Red-black tree helpers: `_Rb_tree_increment`, `_Rb_tree_decrement`, `_Rb_tree_rotate_left`, `_Rb_tree_rotate_right`, `_Rb_tree_rebalance_for_erase`, `_Rb_tree_insert_and_rebalance`, and `_Rb_tree_black_count`.
- Character conversion exports: floating `std::from_chars`, `std::to_chars`, `_Float128` overloads, and helper symbols for float16/bfloat16 conversions.
- Thread/future support such as `notify_all_at_thread_exit`, `std::thread::_State` RTTI/vtable objects, and future state/result vtables.
- Hash helpers `_Hash_bytes` and `_Fnv_hash_bytes`.

## Exported Object Surface

The `OBJECT` section is broad and includes several categories of ABI-significant data:

- RTTI/typeinfo objects (`_ZTI*`), typeinfo names (`_ZTS*`), vtables (`_ZTV*`), and VTT tables (`_ZTT*`) for libstdc++, libsupc++, C++ ABI implementation classes, facets, streams, exceptions, filesystem errors, polymorphic memory resources, codecvt specializations, and standard runtime classes.
- Locale facet IDs and guard variables (`id` and `_ZGV...2idE`) for classic and `std::__cxx11` facets including `ctype`, `codecvt`, `collate`, `num_get`, `num_put`, `messages`, `numpunct`, `time_get`, `time_put`, `money_get`, and `money_put`.
- Standard stream globals such as `std::cin`, `std::cout`, `std::cerr`, `std::clog`, `std::wcin`, `std::wcout`, `std::wcerr`, and `std::wclog`.
- Locale category masks and iostream format/openmode/state constants such as `std::locale::all`, `std::locale::numeric`, `std::ios_base::in`, `out`, `app`, `binary`, `goodbit`, `badbit`, `failbit`, `eofbit`, `skipws`, `showbase`, `showpoint`, `fixed`, `scientific`, and related fields.
- `std::numeric_limits` constants for fundamental, extended integer, floating, decimal floating, and base limit types, with sizes commonly `1`, `4`, or `8`.
- C++ ABI fundamental pointer/typeinfo names and typeinfo objects for scalar, pointer, pointer-to-const, decimal floating, and `_Float128`-related types.
- String ABI constants such as old-ABI `std::basic_string` `_Rep` static storage, `_S_max_size`, and `npos`, plus C++11 ABI `basic_string<char>` and `basic_string<wchar_t>` `npos`.
- Polymorphic memory resource vtables and RTTI for `std::pmr::memory_resource`, `monotonic_buffer_resource`, `synchronized_pool_resource`, and `unsynchronized_pool_resource`.

Object sizes are embedded in the manifest and vary from 1-byte boolean/static flags through 2440-byte prime-list tables and 272/280-byte standard stream objects. These sizes are particularly target-sensitive on IA-64 because pointer, vtable, and class layout details affect exported data object size.

## Control Flow

There is no in-file execution flow. The practical control flow is imposed by ABI tooling:

1. Build libstdc++/libsupc++ for the IA-64 GNU/Linux target.
2. Extract dynamic symbols from the resulting shared library.
3. Normalize them into the same `FUNC`/`OBJECT` line format with symbol versions and object sizes.
4. Compare the generated symbol list against this baseline.
5. Report missing, added, moved-version, or size-changed symbols as ABI differences.

Within this chunk, ordering is lexical/symbol-list ordering rather than a semantic call graph. Related overload sets and object families are grouped by mangled-name sort order, but symbol families can cross chunk boundaries. The start of this chunk continues a `std::__cxx11::basic_string<wchar_t>` family begun earlier, while the end of this chunk is also the end of the source file.

## State

The state encoded here is the expected exported ABI state for one target configuration:

- Export kind: function or object.
- For objects, expected exported object size.
- Mangled symbol spelling, including ABI tags such as `B5cxx11`, namespace spelling such as `std::__cxx11`, template arguments, thunks, and C++ ABI internal names.
- ELF symbol version node, such as `GLIBCXX_3.4.21` or `CXXABI_1.3.14`.

Important state visible in this chunk includes dual ABI coverage: old ABI `std::basic_string`/facet/stringstream symbols coexist with `std::__cxx11` symbols. This preserves compatibility for code compiled against either ABI. The chunk also records target-specific IA-64 C++ ABI thunks and object sizes, so it should not be generalized to other architectures without checking their separate baseline files.

## Dependencies

Direct dependencies:

- GNU libstdc++ and libsupc++ exported symbols for `ia64-linux-gnu`.
- ELF symbol version scripts that assign `GLIBCXX_*`, `CXXABI_*`, `CXXABI_FLOAT128`, and `CXXABI_TM_1` versions.
- The IA-64 C++ ABI implementation, including object layout, vtables, VTTs, RTTI, and thunk naming.
- Standard library headers and implementation files for strings, streams, locales, exceptions, memory resources, filesystem, futures/threads, char conversion, and numeric limits.

Repository-level consumers are the libstdc++ ABI checking scripts and tests under the `libstdc++-v3/config/abi` and testsuite infrastructure. The manifest depends on demangling only for human interpretation; the actual ABI comparison uses the exact mangled names and version annotations.

## Risks and Edge Cases

- The chunk starts mid-family. Any whole-file analysis of `std::__cxx11::basic_string<wchar_t>` must include earlier lines before 3514 to see all overloads.
- The file ends at line 6154. A chunk reader must treat line 6154 as the end of this baseline, not as a truncation.
- Symbol version drift is high impact. Moving an existing symbol from `GLIBCXX_3.4.21` to a newer version, or from `CXXABI_1.3` to a later C++ ABI node, would break the intended compatibility contract.
- Object size drift is target-sensitive. Changes to locale facets, stream objects, `numeric_limits`, PMR classes, RTTI, vtables, or standard stream globals can appear as ABI changes even when source-level APIs seem unchanged.
- Dual ABI symbols are easy to confuse. Old `std::basic_string` exports and `std::__cxx11::basic_string` exports must both be preserved where listed.
- IA-64 thunk and VTT entries are compiler/ABI-layout artifacts. Removing or renaming them indirectly through class hierarchy changes can create ABI regressions that are not obvious from public declarations.
- Newer feature symbols are mixed into an older baseline namespace. Examples include char conversion additions, `ios_base_library_init`, syncbuf mutex support, PMR vtables, char8_t codecvt IDs, float16/bfloat16 helpers, and default-construction constraint symbols. These must remain versioned at their first-introduced version.
- The `OBJECT` lines include C++ ABI fundamental typeinfo objects and names. These are libsupc++ ABI details; editing only libstdc++ source can still affect this file if the exported C++ ABI runtime changes.
- Some demangled names may be ambiguous or incomplete under the available demangler for newer encodings, so the exact mangled form remains authoritative.

## Unresolved Cross-Chunk References

- Lines before 3514 contain the beginning of the C++11 ABI `std::basic_string` families. This chunk only completes the wide-character `std::__cxx11::basic_string<wchar_t>` block and later families.
- Earlier chunks are needed to account for all `FUNC` entries before the visible `std::__cxx11::basic_string<wchar_t>` continuation point.
- Whole-file counts and family-complete API inventories require merging this report with the prior chunk for the same source file.
- Implementation origins for individual exports are not visible in this baseline file. Mapping a symbol to source requires cross-referencing libstdc++ implementation files, headers, symbol version scripts, and the generated ABI extraction output.
- No final per-file conclusion should be drawn from this chunk alone, especially for string, locale, stream, and exception families that have related entries outside the requested range.

