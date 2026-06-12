# Research: sources/gcc/libstdc++-v3/config/abi/post/s390x-linux-gnu/32/baseline_symbols.txt

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_755036103ed7_0001: lines 1-3430
- chunk_1c50362c8d5e_0002: lines 3431-6084

## Synthesized Findings

### chunk_755036103ed7_0001 lines 1-3430

# Chunk Research: chunk_755036103ed7_0001

Source: `sources/gcc/libstdc++-v3/config/abi/post/s390x-linux-gnu/32/baseline_symbols.txt`  
Line range: 1-3430

## Scope

This chunk is the first 3430 entries of the s390x-linux-gnu 32-bit libstdc++ ABI baseline symbol file. It is not executable source code; it is a generated-looking linker ABI contract consumed by libstdc++ ABI checks. Every line in this range has the `FUNC:` prefix and records one exported function symbol with an ELF symbol version, for example `@@GLIBCXX_3.4`, `@@CXXABI_1.3`, or `@@GLIBCXX_LDBL_3.4`.

The full file has 6084 lines, so this chunk covers the beginning through the start of the C++11 ABI `std::__cxx11::basic_string<char>` constructor set. It stops at:

`FUNC:_ZNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEC1IN9__gnu_cxx17__normal_iteratorIPcS4_EEvEET_SA_RKS3_@@GLIBCXX_3.4.21`

The next chunk is expected to continue the remaining `std::__cxx11::basic_string` constructor and member-function exports plus later non-function/object/typeinfo entries, if present.

## ABI Entry Format

The visible schema is:

`FUNC:<mangled-name>@@<default-version>` or occasionally `FUNC:<mangled-name>@<non-default-version>`.

Meaning:

- `FUNC` marks a function export.
- The mangled name is the Itanium C++ ABI symbol spelling used by GCC/libstdc++.
- `@@` marks the default exported version for symbol resolution.
- Single `@` marks a non-default compatibility version retained for old binaries.
- Version namespaces include `GLIBCXX_*`, `CXXABI_*`, and `GLIBCXX_LDBL_*`.

Observed counts in this chunk:

- `FUNC`: 3430 entries.
- `GLIBCXX_3.4`: 1610 entries.
- `GLIBCXX_3.4.21`: 800 entries.
- `GLIBCXX_3.4.26`: 361 entries.
- `GLIBCXX_LDBL_3.4`: 184 entries.
- `CXXABI_1.3`: 48 entries.
- Other visible versions include `GLIBCXX_3.4.1`, `.2`, `.4`, `.5`, `.6`, `.7`, `.9`, `.10`, `.11`, `.13`, `.14`, `.15`, `.16`, `.17`, `.18`, `.19`, `.20`, `.22`, `.23`, `.25`, `CXXABI_1.3.3`, `.5`, `.8`, `.10`, `.11`, `GLIBCXX_LDBL_3.4.7`, and `GLIBCXX_LDBL_3.4.10`.

## Exported API Surface

### Transactional Memory Exception Symbols

The chunk begins with `_ZGTt...` transactional-memory clones for exception APIs:

- `std::logic_error`, `std::runtime_error`, and their derived exception classes.
- `std::exception` and `std::bad_exception`.
- Constructors from `char const*` and `std::__cxx11::basic_string`.
- Destructors and `what()` methods.

These entries are versioned mostly as `GLIBCXX_3.4.22` or `CXXABI_1.3.10`. They imply that s390x 32-bit exports transactional-memory-aware variants of core exception operations.

### C++ ABI Runtime Type Information

The chunk exports destructors and virtual helper methods for `__cxxabiv1` type-info classes:

- `__enum_type_info`
- `__array_type_info`
- `__class_type_info`
- `__pbase_type_info`
- `__pointer_type_info`
- `__function_type_info`
- `__si_class_type_info`
- `__vmi_class_type_info`
- `__fundamental_type_info`
- `__pointer_to_member_type_info`

It also includes runtime RTTI/catch/dynamic-cast helpers such as `__do_catch`, `__do_upcast`, `__do_dyncast`, `__do_find_public_src`, `__is_pointer_p`, and `__is_function_p`. These are core C++ ABI exports, tied to exception matching, dynamic casting, and type identification.

### Debug Iterators and GNU Extensions

Visible `__gnu_debug` and `__gnu_norm` exports include:

- `_Safe_iterator_base` attachment, detachment, singularity, comparison, and mutex access.
- `_Safe_sequence_base` detach/swap/revalidation operations.
- `_Safe_local_iterator_base` and `_Safe_unordered_container_base` support for unordered containers.
- `__gnu_norm::_List_node_base` list hook, unhook, transfer, reverse, and swap.

`__gnu_parallel::Settings::{get,set}` is also present, along with `__gnu_cxx` support APIs:

- Atomic helpers: `__atomic_add`, `__exchange_and_add`.
- Pool allocator internals: `__pool_alloc_base`, `__pool<false>`, `__pool<true>`, and `free_list`.
- `stdio_sync_filebuf<char>` and `stdio_sync_filebuf<wchar_t>` file access, stream-buffer operations, constructors, destructors, move construction, and move assignment.
- `__verbose_terminate_handler` and `__freeres`.

### Legacy `std::string` and `std::wstring`

The chunk includes extensive pre-C++11 ABI string exports:

- `std::string` symbols encoded as `Ss`.
- `std::basic_string<wchar_t>` symbols encoded as `SbIwSt11char_traitsIwESaIwEE`.

Covered methods include:

- Accessors: `at`, `operator[]`, `begin`, `end`, `rbegin`, `rend`, `data`, `c_str`, `size`, `length`, `capacity`, `max_size`, `empty`, `front`, `back`.
- Search and comparison: `find`, `rfind`, `find_first_of`, `find_last_of`, `find_first_not_of`, `find_last_not_of`, `compare`, `substr`, `copy`.
- Mutation: `append`, `assign`, `insert`, `replace`, `erase`, `reserve`, `resize`, `clear`, `push_back`, `pop_back`, `swap`, `operator+=`, assignment operators.
- Internal representation helpers: `_Rep` allocation/disposal/refcount/leak/sharability helpers, `_M_check`, `_M_limit`, `_M_mutate`, `_M_leak`, `_M_data`, `_M_copy`, `_M_move`, `_M_assign`, `_S_construct`, `_S_copy_chars`, `_S_empty_rep`, `_S_compare`.
- C++11/14/17 compatibility additions on the old ABI, such as initializer-list operations, move operations, `shrink_to_fit`, `front`/`back`, `pop_back`, `data()` non-const, and `string_view` conversion wrappers.

Several symbols have both default and non-default versions, for example `_M_disjunct`, `_M_check_length`, `_Rep::_M_set_length_and_sharable`, `_M_copy`, `_M_move`, `_M_assign`, and stream `ignore` overloads. These are compatibility aliases where old binaries may bind to older behavior while new code resolves the default version.

### C++11 ABI `std::__cxx11` Strings and Locales

The chunk contains a large `std::__cxx11` surface:

- `std::__cxx11::basic_string<char>` and `basic_string<wchar_t>` const member APIs and many mutating APIs.
- `std::__cxx11::basic_stringbuf`, `basic_stringstream`, `basic_istringstream`, and `basic_ostringstream` string-returning APIs.
- `std::__cxx11` locale facets: `moneypunct`, `money_get`, `money_put`, `messages`, `numpunct`, `time_get`, and `collate`, for both `char` and `wchar_t`.

The range ends mid-family in the `std::__cxx11::basic_string<char>` constructor exports, so complete C++11 string coverage cannot be determined from this chunk alone.

### Filesystem

The chunk contains `std::filesystem` exports introduced at `GLIBCXX_3.4.26`, for both the non-`__cxx11` path ABI spelling and the `std::filesystem::__cxx11` path ABI spelling. Visible APIs include:

- Queries: `status`, `symlink_status`, `file_size`, `hard_link_count`, `space`, `is_empty`, `equivalent`, `current_path`, `temp_directory_path`.
- Path resolution and conversion: `absolute`, `canonical`, `weakly_canonical`, `relative`, `proximate`, `read_symlink`.
- Mutations: `copy`, `copy_file`, `copy_symlink`, `create_symlink`, `create_directory_symlink`, `create_directory`, `create_directories`, `create_hard_link`, `permissions`, `remove`, `remove_all`, `rename`, `resize_file`, `last_write_time`.
- Iterators: `directory_iterator` and `recursive_directory_iterator` constructors, increment, pop, recursion control, destructors, and dereference-like const accessors.
- `filesystem_error` constructors/destructors and accessors `what`, `path1`, `path2`.
- `path` operations: root/relative/parent components, lexical normalization/relative/proximate, compare, append/concat, remove/replace filename/extension, component splitting, list begin/end and deleter helpers.

These entries depend on OS filesystem behavior, `std::error_code`, `std::chrono`, path string ABI variants, directory resource ownership, and shared-pointer state for directory iteration.

### Locale, Facets, and Formatting

This range contains dense locale and formatting exports:

- `std::locale`, `std::locale::facet`, and `std::locale::_Impl` constructors, destructors, category/facet replacement, cache installation, `classic`, `global`, and normalization.
- `std::ctype<char>` and `std::ctype<wchar_t>` classification, conversion, `classic_table`, and initialization.
- `std::codecvt` and `codecvt_byname` for `char`, `wchar_t`, `char16_t`, `char32_t`, UTF-8, UTF-16, and UTF-8/UTF-16 bases.
- `std::collate`, `messages`, `moneypunct`, `numpunct`, `time_get`, `time_put`, and corresponding `_byname` facets.
- `std::__timepunct` and punctuation cache objects.
- Numeric and monetary extraction/insertion facets, including `num_get`, `num_put`, `money_get`, and `money_put`.

The chunk includes long-double-specific `GLIBCXX_LDBL_*` exports under `std::__gnu_cxx_ldbl128`, such as `num_get`, `num_put`, `money_get`, and `money_put` for `char`/`wchar_t` stream-buffer iterators. This is architecture-sensitive ABI for platforms where long double symbol handling needs separate versioning.

### I/O Streams and Buffers

Visible stream APIs include:

- Narrow aliases: `std::istream` (`Si`), `std::ostream` (`So`), and `std::iostream` (`Sd`).
- Wide templates: `basic_istream<wchar_t>`, `basic_ostream<wchar_t>`, `basic_iostream<wchar_t>`.
- `basic_ios<char>` and `basic_ios<wchar_t>` state accessors and conversions.
- `basic_streambuf<char>` and `basic_streambuf<wchar_t>` get/put area accessors, public wrappers, virtual hooks, construction/destruction, assignment, swapping, and safe bump helpers.
- `basic_filebuf<char>` and `basic_filebuf<wchar_t>` open/close/sync/seek/buffer/conversion/pback operations, plus move support and `std::string`/`std::__cxx11::basic_string` open overloads.
- `basic_fstream`, `basic_ifstream`, and `basic_ofstream` for `char` and `wchar_t`.
- `basic_stringbuf` operations for legacy string buffers.
- Legacy `strstream`, `istrstream`, `ostrstream`, and `strstreambuf`.

The file-related entries bind the ABI to C stdio types (`_IO_FILE`), file descriptors, pthread mutexes, locale conversion state (`__mbstate_t`), `std::ios_base` modes, and stream position types.

### Exceptions, Error Categories, Futures, Threads, and PMR

Exception and error APIs in this chunk include:

- `std::exception`, `std::bad_exception`, `std::bad_alloc`, `std::bad_cast`, `std::bad_typeid`, `std::bad_weak_ptr`, `std::bad_array_length`, `std::bad_array_new_length`, `std::nested_exception`.
- `std::logic_error`, `runtime_error`, and derived standard exception classes, including constructors from legacy string, C++11 string, `char const*`, copy/move operations, destructors, and `what`.
- `std::regex_error`.
- `std::ios_base::failure`, including the C++11 ABI `B5cxx11` spelling.
- `std::error_category`, `std::_V2::error_category`, `generic_category`, `system_category`, `std::error_code`, `std::system_error`, and `std::lock_error`.

Concurrency-related entries include:

- `std::thread` start, join, detach, hardware concurrency, and internal state destructors.
- `std::this_thread::__sleep_for`.
- `std::__future_base` state/result destructors and ready-state update helper.
- `std::__atomic_futex_unsigned_base` futex wait/notify helpers.
- `std::chrono::{system_clock,steady_clock}::now`.

Memory-resource exports include `std::pmr` resource getters/setters and pool/monotonic resource allocation, deallocation, release, construction, and destruction at `GLIBCXX_3.4.26`.

### Miscellaneous Standard Library Support

Other visible APIs include:

- `std::allocator<char>` and `std::allocator<wchar_t>` constructors/destructors.
- `std::_Sp_locker` shared-pointer locking helper.
- `std::__detail::_Prime_rehash_policy` bucket/rehash helpers.
- TR1 and standard hash specializations for strings, error codes, and long double variants.
- `std::random_device` initialization, finalization, value generation, and entropy support.
- `std::List_node_base` and `std::__norm::_List_node_base` list internals.
- `std::char_traits<char/wchar_t>::eq` compatibility-versioned exports.
- `std::valarray<size_t>::size`, `std::gslice::_Indexer`, and `std::__num_base::_S_format_float`.

## Control Flow

There is no runtime control flow in this text file. The relevant control flow is build/test-time:

1. A configured libstdc++ build for the `s390x-linux-gnu/32` ABI emits the actual exported dynamic symbols from its shared library.
2. ABI checking tools compare those actual symbols and versions against this baseline.
3. Missing, extra, or differently-versioned symbols are interpreted as ABI drift for this target configuration.
4. Runtime dynamic linking later uses the recorded symbol names and versions indirectly: binaries linked against a versioned symbol require compatible definitions from `libstdc++.so`.

Within the exported APIs, runtime control flow is delegated to the compiled libstdc++ implementation, not encoded here. The symbol list nevertheless exposes virtual dispatch surfaces (`do_get`, `do_put`, `do_in`, `do_out`, `underflow`, `overflow`, `seekoff`, destructors), exception-handling hooks, filesystem operations, stream-buffer hooks, and locale facet callbacks that external binaries may call or override through ABI-stable entry points.

## State and Data Model

The chunk describes an ABI state boundary rather than in-memory declarations. State implied by the exported functions includes:

- C++ exception object state and RTTI metadata for `CXXABI_*` and standard exception classes.
- Legacy copy-on-write string representation state for `std::string`/`std::wstring` `_Rep` helpers.
- C++11 ABI string local-buffer/capacity/allocator state for `std::__cxx11::basic_string`.
- Locale facet caches, reference-counted locale implementation state, C locale handles, and punctuation/time formatting caches.
- Stream-buffer get/put pointers, file descriptors, stdio file handles, pback buffers, conversion states, and iostream error state.
- Filesystem path component lists, directory iteration stacks, error-code propagation, and file-time values.
- Shared-pointer locking, future readiness/result state, thread state, futex wait words, and PMR resource ownership.
- Debug iterator attachment graphs and safe-sequence bookkeeping.

The baseline itself is order-sensitive only insofar as tools compare sorted/generated ABI symbol lists. Manual edits to names, versions, or default/non-default markers can change compatibility results without changing compiled code.

## Dependencies

Primary dependencies visible from the symbol names:

- GCC Itanium C++ ABI mangling and symbol-versioning conventions.
- libstdc++ version scripts that assign `GLIBCXX_*`, `CXXABI_*`, and `GLIBCXX_LDBL_*` versions.
- Target configuration `s390x-linux-gnu/32`, including 32-bit ABI type encodings such as `i` for stream sizes in many legacy signatures and `y` for unsigned long long file sizes.
- glibc and POSIX-facing types such as `_IO_FILE`, `pthread_mutex_t`, locale structures, file descriptors, futex words, and filesystem syscalls.
- libstdc++ dual ABI support: legacy `std::string`/`std::wstring` and `std::__cxx11::basic_string`.
- Long-double ABI handling through `GLIBCXX_LDBL_*` and `std::__gnu_cxx_ldbl128`.
- C++ standard library subsystems: exceptions, RTTI, strings, locale, iostreams, filesystem, threads, futures, chrono, PMR, random, regex, TR1 hash, and debug-mode containers.

## Risks

- ABI regressions: removing or renaming any line in this range can break binaries that require the symbol/version pair.
- Version-marker risk: changing `@@` to `@`, or vice versa, changes the default symbol selected by new links.
- Dual-ABI risk: legacy `Ss`/`SbIw...` and C++11 `std::__cxx11` string symbols coexist; conflating them would break either old or new ABI users.
- Compatibility-alias risk: lines with both old and new versions for the same logical operation must remain intentionally duplicated.
- Architecture risk: this file is target-specific. Importing symbols from another architecture or word-size baseline can silently encode wrong sizes, type manglings, or long-double behavior.
- Filesystem and PMR risk: many `GLIBCXX_3.4.26` symbols are newer C++17-era ABI surface; missing one can affect high-level source features even if older tests pass.
- Long-double risk: `GLIBCXX_LDBL_*` symbols are easy to overlook because they mirror ordinary locale/numeric APIs but are separately versioned.
- Truncation risk: this chunk ends inside the `std::__cxx11::basic_string<char>` constructor family, so conclusions about that class are incomplete without the following chunk.

## Unresolved Cross-Chunk References

- The next chunk should continue `std::__cxx11::basic_string<char>` constructors and likely its remaining member functions. This chunk cannot establish complete C++11 `basic_string<char>` ABI coverage by itself.
- Object, typeinfo, vtable, TLS, or data-symbol entries, if present later in the file, are outside this range; this chunk covers only `FUNC` entries.
- The complete `std::__cxx11::basic_string<wchar_t>` mutating surface may also continue outside the range, depending on later ordering.
- Any final merged report should reconcile this chunk's function-only early range with later chunks that may include additional symbol kinds and later library subsystems.


### chunk_1c50362c8d5e_0002 lines 3431-6084

# Chunk Research: chunk_1c50362c8d5e_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/s390x-linux-gnu/32/baseline_symbols.txt`
Line range: 3431-6084

## Scope and Role

This chunk is the final 2,654-line slice of the s390x-linux-gnu 32-bit libstdc++ ABI baseline symbol list. It is reference data rather than executable source: each row records a symbol kind, optional object size, mangled symbol name, and exported symbol-version node. The slice starts inside the C++11 `std::__cxx11::basic_string<char>` export family, continues through `std::__cxx11::basic_string<wchar_t>`, locale facets, streams, free operators, exception/runtime support, allocator functions, long-double math aliases, and then switches from `FUNC` rows to `OBJECT` rows at line 4603.

Within this range there are 1,172 function rows and 1,482 object rows. Version usage is mixed: the chunk preserves the original `GLIBCXX_3.4` ABI, newer `GLIBCXX_3.4.21` C++11 ABI additions, `GLIBCXX_3.4.26` string-view/char8_t-related additions, long-double `GLIBCXX_LDBL_3.4` and `CXXABI_LDBL_1.3` variants, and C++ ABI runtime nodes from `CXXABI_1.3` through later minor nodes.

## Visible APIs and ABI Surface

- `std::__cxx11::basic_string<char>` rows at the start of the chunk cover constructors, destructor aliases, assignment, subscript, append, and operator-plus-equals symbols. The chunk begins at line 3431 after other `basic_string<char>` member functions have already appeared in the previous chunk, so this is not a complete family by itself.
- `std::__cxx11::basic_string<wchar_t>` rows cover allocation helpers, construction helpers, local-buffer access, copy helpers, shrink/reserve/resize/replace/insert/erase/push/pop operations, comparison, substring, assignment, iterators, and constructors/destructors. Most are versioned `GLIBCXX_3.4.21`, with allocator move helpers at `GLIBCXX_3.4.23` and string-view wrapper helpers at `GLIBCXX_3.4.26`.
- C++11 locale facet exports include `std::__cxx11::collate`, `messages`, `money_get`, `money_put`, `moneypunct`, `moneypunct_byname`, `numpunct`, and `time_get` specializations for narrow and wide character streams. These appear as constructors, virtual destructors, `use_facet`, `has_facet`, facet `id` objects, typeinfo, type names, guard variables, and vtables.
- Legacy locale, stream, and string ABI rows remain present for compatibility: old `std::basic_string`, `std::basic_stringbuf`, `std::basic_stringstream`, `basic_istringstream`, `basic_ostringstream`, `strstream`, streambuf/filebuf/fstream/iostream classes, old locale facets, and free insertion/extraction/operator+ overloads.
- Runtime ABI exports include `operator new`, `operator delete`, array allocation/deallocation variants, aligned allocation/deallocation variants, `__cxa_*` exception and guard routines, vector construction/destruction helpers, `__dynamic_cast`, `__gxx_personality_v0`, and pure/deleted virtual handlers.
- Object exports cover symbol version-marker objects, locale facet static `id` members, guard variables for those ids, `std::ios_base` flag constants, `std::numeric_limits<T>` static constants, standard stream globals, typeinfo objects (`_ZTI*`), type-name strings (`_ZTS*`), construction vtables (`_ZTT*`), and virtual tables (`_ZTV*`).
- The chunk contains 727 `__cxx11`-namespace rows, 56 `__gnu_cxx_ldbl128` rows, 458 `numeric_limits` rows, 271 typeinfo rows, 237 type-name rows, and 185 vtable rows.

## Control Flow and Data Ordering

There is no executable control flow in this chunk. The operational behavior is in the ABI-checking pipeline that consumes the file: libstdc++ build/test tooling compares an actually built shared library's exported dynamic symbols against this baseline for the configured target.

The visible ordering is significant as generated baseline data. The `FUNC` section continues from earlier chunks and ends at line 4602. The `OBJECT` section begins at line 4603 with zero-sized version-node sentinels such as `CXXABI_1.3` and `GLIBCXX_3.4`, then proceeds through object exports grouped mostly by recorded size and symbol-name sort order. Any generator or checker that assumes `FUNC` rows before `OBJECT` rows, or stable sorting by kind/size/name, depends on this shape.

Function rows encode callable ABI entry points: mangled C++ names generally use the `@@VERSION` default-version form, while several long-double math compatibility symbols use single-`@` version syntax such as `acosl@GLIBCXX_3.4.3`. Object rows encode exported data ABI: `OBJECT:<size>:<symbol>@@<version>` for normal symbols and `OBJECT:0:<version-node>` for version marker entries.

## State Captured by the Chunk

- The primary state is the platform ABI contract for 32-bit s390x libstdc++: symbol presence, symbol kind, exported object size, mangled name, and version node.
- C++11 dual-ABI state is visible through side-by-side old ABI and `std::__cxx11` symbols. `GLIBCXX_3.4.21` is the dominant newer version in the function set, while `GLIBCXX_3.4` remains dominant in object rows for legacy streams, facets, numeric limits, and RTTI.
- Locale facet initialization state is represented by exported `locale::id` objects and guard variables (`_ZGV...2idE`) for old ABI, C++11 ABI, and long-double facet variants.
- RTTI and polymorphic class layout state is represented by `_ZTI`, `_ZTS`, `_ZTV`, and `_ZTT` object rows. Recorded sizes such as 8-byte typeinfo pointers/objects, 52/60/64-byte vtables, and longer type-name strings are part of the ABI baseline for this 32-bit target.
- Numeric traits state is represented by `std::numeric_limits<T>` boolean and integer constants. One-byte constants cover boolean traits such as `is_signed`, `is_integer`, `has_infinity`, and related flags; four-byte constants cover integer-valued traits such as radix, digits, exponents, denorm style, and round style. `char8_t` (`Du`) entries are versioned `GLIBCXX_3.4.26`.
- Long double and IBM extended/128-bit floating compatibility state is visible through `GLIBCXX_LDBL_3.4`, `CXXABI_LDBL_1.3`, and `__gnu_cxx_ldbl128` locale facet rows.

## Dependencies

- This baseline depends on libstdc++ symbol-version scripts and build rules that assign `GLIBCXX_*`, `CXXABI_*`, `GLIBCXX_LDBL_*`, and `CXXABI_LDBL_*` nodes to exported symbols.
- The exact symbol set depends on the s390x GNU/Linux 32-bit ABI, including object sizes, pointer width, C++ ABI layout, long-double mode, exception ABI, and default symbol versions.
- The mangled names depend on the Itanium C++ ABI mangling scheme used by GCC for this target. Consumers normally compare these names directly, although demangling helps research.
- Many rows depend on libstdc++ implementation families outside this text file: `basic_string`, streams, locale facets, `numeric_limits`, `std::error_category`, futures, threads, atomics, exception support, allocation support, and libsupc++ runtime code.
- The chunk's content also depends on adjacent baseline chunks because line 3431 is not a semantic boundary. The previous chunk contains earlier members of the same `std::__cxx11::basic_string<char>` family, and the file-level baseline begins before this range with other function exports.

## Risks and Invariants

- Removing, renaming, resizing, or re-versioning any row in this chunk is an ABI break unless paired with an intentional baseline update for the target. Object-size changes are especially risky for RTTI/vtable/facet-id/numeric-limits rows.
- `std::__cxx11` and legacy symbols must coexist. Accidentally collapsing old `std::basic_string`/stream symbols into C++11 ABI symbols, or changing version nodes from `GLIBCXX_3.4` to `GLIBCXX_3.4.21`, would break binaries built against older libstdc++ ABIs.
- The version-node sentinel rows (`OBJECT:0:...`) are not ordinary exported C++ data objects. Parsers must treat them as baseline version markers, not as malformed object entries missing a symbol name.
- Single-`@` long-double math rows differ from the dominant `@@` default-version syntax. Tools that split only on `@@` can misclassify `acosl@GLIBCXX_3.4.3` and related entries.
- Object row sizes are target-specific. The same mangled RTTI or vtable name can have a different baseline size on a different architecture or ABI mode; this file should not be generalized to non-s390x or non-32-bit targets.
- Guard variable rows and locale facet `id` rows are coupled. A change to facet instantiation or initialization can alter both the public data object and its guard symbol.
- `GLIBCXX_3.4.26` additions in this range include string-view wrappers, `codecvt` `char8_t`/Unicode forms, and `numeric_limits<char8_t>`. Backporting or conditional compilation around these features can create subtle target-specific baseline drift.
- Vtable and typeinfo rows encode polymorphic ABI layout. Even if C++ source-level APIs appear unchanged, adding/removing virtual functions, changing inheritance, or changing key-function emission can affect these rows.

## Unresolved Cross-Chunk References

- The range begins mid-family for `std::__cxx11::basic_string<char>`. Earlier member functions, helpers, and possibly related free functions are in the previous chunk.
- File-level context before line 3431 is needed to know all function exports, all old-ABI string exports, and the exact transition into this chunk.
- This final chunk ends at the physical end of `baseline_symbols.txt`, so there is no later chunk for this file, but full interpretation still requires merging with prior chunks in source order.
- The baseline does not identify the source files that define each symbol. Mapping rows back to implementation requires cross-referencing libstdc++ headers, source files, symbol version maps, and generated ABI-check output.
- The chunk does not show the scripts that generated the baseline or the checker that consumes it. Parser behavior around `OBJECT:0` version markers and single-`@` symbols must be confirmed in the ABI tooling.

