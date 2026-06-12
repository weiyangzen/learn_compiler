# Research: sources/gcc/libstdc++-v3/config/abi/post/i386-solaris/amd64/baseline_symbols.txt

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_0f51488e25e8_0001: lines 1-3507
- chunk_07d6f024a0a6_0002: lines 3508-6112

## Synthesized Findings

### chunk_0f51488e25e8_0001 lines 1-3507

# Chunk Research: chunk_0f51488e25e8_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/i386-solaris/amd64/baseline_symbols.txt`
Line range: 1-3507

## Scope

This chunk is the first 3507 lines of the libstdc++ ABI baseline for the `i386-solaris/amd64` target. It is not C++ implementation code; it is a generated/reference symbol inventory used by libstdc++ ABI checks to decide which exported dynamic symbols and GNU symbol versions are expected for this Solaris AMD64 configuration.

Every visible entry in this range is a `FUNC:` record. The records contain Itanium C++ ABI mangled names plus a default symbol-version suffix such as `@@GLIBCXX_3.4.21` or `@@CXXABI_1.3.8`. The chunk starts at `FUNC:_ZGIW3std@@GLIBCXX_3.4.35` and ends mid-run of `std::__cxx11::basic_string<wchar_t, ...>` constructors at `FUNC:_ZNSt7__cxx1112basic_stringIwSt11char_traitsIwESaIwEEC1ESt16initializer_listIwERKS3_@@GLIBCXX_3.4.21`.

## APIs And ABI Surface

- The chunk lists 3507 function exports: 3424 under `GLIBCXX_*` versions and 83 under `CXXABI_*` versions.
- C++ ABI runtime exports include `__cxxabiv1` RTTI type-info destructors and matching/cast helpers, `std::type_info` helpers, exception pointer operations, `bad_array_length`, `bad_array_new_length`, `nested_exception`, and transactional-memory clone symbols for standard exceptions.
- GNU extension and support exports include `__gnu_debug` safe iterator/container hooks, `__gnu_parallel::Settings`, `__gnu_cxx` atomic helpers, pool allocator helpers, `stdio_sync_filebuf`, and `__verbose_terminate_handler`.
- Core standard-library exports cover old ABI `std::string`/`std::wstring` symbols (`Ss` and `SbIw...`) and new ABI `std::__cxx11::basic_string<char/wchar_t>` symbols. These include constructors, destructors, assignment, append/insert/replace/erase, capacity, element access, C++20 `starts_with`/`ends_with`, string-view conversion, and internal helpers such as `_M_create`, `_M_mutate`, `_M_dispose`, and `_M_local_data`.
- I/O exports cover `basic_ios`, `basic_istream`, `basic_ostream`, `basic_iostream`, `basic_streambuf`, `basic_filebuf`, `basic_fstream`, `basic_ifstream`, `basic_ofstream`, `basic_stringbuf`, `basic_stringstream`, `basic_istringstream`, and `basic_ostringstream`, for both narrow and wide character instantiations.
- Locale/facet exports include `ctype`, `codecvt`, `collate`, `messages`, `numpunct`, `moneypunct`, `time_get`, `time_put`, and their `*_byname` variants, with both old-string ABI and `std::__cxx11` variants.
- Filesystem exports are prominent: 280 visible records reference `std::filesystem`, covering `path`, `directory_iterator`, `recursive_directory_iterator`, status/query operations, symlink and hard-link operations, copy/remove/rename, canonical/relative/proximate path functions, `filesystem_error`, and dual old/new ABI path/error overloads.
- Newer library areas visible in this chunk include `std::chrono` timezone database/time-zone functions, `std::pmr` memory resources and pool resources, `std::condition_variable`, `condition_variable_any`, `std::future` internals, regex errors, error categories, codecvt UTF-8/UTF-16 facets, and shared-pointer internals used by filesystem iterators.

## Versioning Shape

The visible symbol versions range from the original `GLIBCXX_3.4` baseline through `GLIBCXX_3.4.35`, and from `CXXABI_1.3` through `CXXABI_1.3.17`.

Major visible clusters:

- `GLIBCXX_3.4`: 1579 entries, mostly original iostream, locale, old string, strstream, and basic support symbols.
- `GLIBCXX_3.4.21`: 947 entries, dominated by the dual ABI rollout for `std::__cxx11` strings, locales, streams, exceptions, and move/swap additions.
- `GLIBCXX_3.4.26`: 369 entries, heavily filesystem and string-view/path integration.
- `GLIBCXX_3.4.35`: 53 entries, including namespace initializer symbols, C++20 string prefix/suffix checks, `__cow_string`, allocator-constrained default constructors, and const debug-container compatibility functions.
- `CXXABI_*`: 83 entries, mostly ABI runtime, RTTI, exception propagation, and newer exception-pointer cast/reference-count helpers.

## Control Flow

There is no executable control flow in this file. At build/test time, libstdc++ ABI tooling treats the file as ordered data:

- The built shared library's exported symbols are collected for the target.
- Collected symbols are normalized into the same `TYPE:mangled@@VERSION` form.
- The normalized export set is compared against this baseline.
- Missing, extra, or differently versioned symbols indicate an ABI regression, intentional ABI addition requiring baseline update, or target/toolchain mismatch.

The line order is semantically useful for review and reproducibility but the effective behavior is set membership plus exact version binding. The chunk boundary is arbitrary and splits a long contiguous run of `std::__cxx11::basic_string<wchar_t>` symbols.

## State And Invariants

- Each line encodes one expected exported function symbol for Solaris AMD64 libstdc++.
- The `FUNC:` prefix is the symbol kind; no object/data symbols are visible in this chunk.
- The `@@` suffix marks the default exported version for the symbol. Changing this suffix is an ABI-affecting change even when the mangled name is unchanged.
- Old string ABI symbols and `std::__cxx11` symbols coexist. This is deliberate dual-ABI state; removing either side can break already-built consumers.
- Many symbols expose template instantiation internals and private implementation helpers because they are part of the historical dynamic ABI. Their names should not be treated as freely refactorable implementation details once exported.
- Constructors/destructors appear in Itanium ABI variants (`C1`, `C2`, `D0`, `D1`, `D2`), and all relevant variants must remain consistently exported/versioned.

## Dependencies

- The file depends on GCC/libstdc++ ABI generation scripts and the platform's linker symbol-version support; it is consumed by libstdc++ ABI compatibility tests, not by normal library compilation.
- Symbol names are produced from libstdc++ and libsupc++ implementation sources, headers, explicit template instantiations, and version scripts.
- The ABI namespace and version tags depend on libstdc++ configuration for Solaris AMD64, including dual ABI settings, C++ ABI runtime integration, filesystem availability, threading support, locale backends, and target-specific symbol version maps.
- Correct interpretation of mangled names depends on the Itanium C++ ABI mangling scheme used by GCC on this target.

## Risks

- Editing this baseline without a corresponding intentional ABI change can mask a real regression in exported symbols.
- Removing a seemingly internal symbol can still be ABI-breaking because many private libstdc++ helper symbols have been exported historically and are expected by existing binaries.
- Dual ABI entries are easy to confuse: old ABI `std::string` symbols and `std::__cxx11::basic_string` symbols often represent parallel APIs with different version tags.
- The chunk contains recently added `GLIBCXX_3.4.35` entries. Version bumps must stay coordinated with version scripts and adjacent target baselines.
- Filesystem and chrono symbols depend on OS/runtime facilities; target-specific availability differences are expected, so copying entries across platform baselines can create false ABI expectations.
- Because this chunk is only function symbols, any complete ABI review must also account for object symbols, TLS symbols, weak symbols, and later lines outside this range.

## Unresolved Cross-Chunk References

- The file continues after line 3507; this chunk ends in the middle of the `std::__cxx11::basic_string<wchar_t>` constructor/export cluster.
- Later chunks are needed to cover the remaining string methods, non-function symbol kinds if present, version-node records if present, and any trailing metadata.
- The implementation bodies for these exports live throughout libstdc++ and libsupc++, not in this baseline file.
- Full ABI validation requires comparing this chunk with the matching version scripts and generated symbol output for the Solaris AMD64 build.


### chunk_07d6f024a0a6_0002 lines 3508-6112

# Chunk Research: chunk_07d6f024a0a6_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/i386-solaris/amd64/baseline_symbols.txt`  
Line range: 3508-6112

## Scope

This chunk is the final 2,605-line slice of the i386-Solaris amd64 libstdc++ ABI baseline symbol list. It starts in the middle of the exported `std::__cxx11::basic_string<wchar_t, std::char_traits<wchar_t>, std::allocator<wchar_t> >` function family and continues through the end of the file. The records are not executable code; they are ABI data used by libstdc++'s ABI-checking machinery to verify that a built shared library exports exactly the expected symbols, object sizes, symbol kinds, and version nodes for this target.

The visible record forms are:

- `FUNC:<mangled-name>@@<version>` for exported functions.
- `OBJECT:<size>:<mangled-name>@@<version>` for exported data objects, vtables, RTTI records, typeinfo names, version-node marker objects, constants, and facet ids.
- `TLS:<size>:<mangled-name>@@<version>` for exported thread-local storage symbols.

Within this chunk there are 1,093 `FUNC` records, 1,510 `OBJECT` records, and 2 `TLS` records. The requested range ends at physical line 6112, which is also the end of `baseline_symbols.txt`.

## APIs and ABI Surface

The first large group records exported C++11 ABI string and string-stream APIs under `std::__cxx11`, mostly at `GLIBCXX_3.4.21` with later additions at `GLIBCXX_3.4.23`, `GLIBCXX_3.4.26`, `GLIBCXX_3.4.29`, and `GLIBCXX_3.4.35`. It includes wide-string constructors, assignment, concatenation, element access, and string-view/default-construction related overloads. It also includes `basic_stringbuf`, `basic_stringstream`, `basic_istringstream`, and `basic_ostringstream` exports for both `char` and `wchar_t`, including move constructors, allocator-aware constructors, `str()` overloads, `swap`, seek, buffer update, overflow/underflow, and destructor variants.

The chunk exports locale facet APIs in both the old ABI namespace `std` and the C++11 ABI namespace `std::__cxx11`. Visible families include `collate`, `collate_byname`, `messages`, `messages_byname`, `numpunct`, `numpunct_byname`, `moneypunct`, `moneypunct_byname`, `time_get`, `time_get_byname`, `money_get`, `money_put`, `num_get`, `num_put`, and `codecvt`. The entries cover constructors, destructors, initialization helpers such as `_M_initialize_numpunct`, virtual methods, vtables, RTTI objects, typeinfo names, facet `id` objects, and guard variables for facet ids.

The function list also includes lower-level libstdc++ support APIs:

- `std::ios_base` lifecycle, callback, word-storage, move/swap, and `failure` exception constructors/destructors.
- Old `strstream`, `istrstream`, and `ostrstream` compatibility APIs and vtables.
- Allocation and deallocation operator exports, including sized and aligned forms across `GLIBCXX_3.4`, `GLIBCXX_3.4.14`, `GLIBCXX_3.4.17`, and `CXXABI_1.3.11`.
- Atomic flag and wait/notify internals such as `__atomic_flag_wait_explicit`, `__atomic_flag_for_address`, `std::__detail::__wait_impl`, `std::__detail::__notify_impl`, and `std::__detail::__wait_until_impl`.
- C++ formatting support under `std::__format`, including locale encoding conversion and `__do_vformat_to` instantiations for `char` and `wchar_t`.
- `to_chars`/`from_chars` helpers for float16 and bfloat16 values.
- PMR, filesystem, future, thread, error category, exception, bad-cast, bad-alloc, and type-info ABI support objects.

The CXXABI portion records the target's C++ runtime ABI exports: exception handling entry points, guard variable APIs, vector new/delete helpers, dynamic cast and demangling APIs, pointer and class type-info vtables, fundamental type RTTI names, transaction-memory cleanup, and newer exception support such as primary-exception initialization. This chunk also carries the target-specific `CXXABI_FLOAT128` surface for `__float128` typeinfo and pointer typeinfo.

## Control Flow

There is no procedural control flow in this file slice. The effective "flow" is declarative: each line contributes one expected dynamic symbol to the platform baseline. ABI validation tools consume the file as an ordered symbol inventory and compare it against generated symbol dumps from a built libstdc++/libsupc++ library.

The line ordering is still meaningful operationally. Related overloads and ABI families are grouped together, and C++ symbol aliases appear as repeated constructor/destructor forms (`C1`/`C2`, `D0`/`D1`/`D2`) or thunk entries. Later in the chunk, the record stream transitions from functions to many object records sorted primarily by object size, then ends with the two TLS records:

- `TLS:8:_ZSt11__once_call@@GLIBCXX_3.4.11`
- `TLS:8:_ZSt15__once_callable@@GLIBCXX_3.4.11`

ABI check control flow outside this file likely treats `FUNC`, `OBJECT`, and `TLS` differently when comparing symbol type and size. A function symbol may only need name and version matching, while object and TLS records also encode the expected byte size for this amd64 Solaris baseline.

## State and Data

The state represented here is the expected public ABI state for libstdc++ on `i386-solaris/amd64`. It captures symbol names after C++ ABI mangling, ELF/Solaris symbol version nodes, exported object sizes, and TLS object sizes. The dominant version nodes in this chunk are `GLIBCXX_3.4`, `GLIBCXX_3.4.21`, `GLIBCXX_3.4.29`, `GLIBCXX_3.4.31`, `GLIBCXX_3.4.35`, and `CXXABI_1.3`, with older and intermediate GLIBCXX/CXXABI versions preserved for backwards compatibility.

Important data-object families include:

- RTTI objects, typeinfo names, VTTs, and vtables for standard streams, locales, facets, exceptions, `std::thread`, `std::filesystem`, `std::pmr`, `std::__future_base`, and `__cxxabiv1` runtime type categories.
- `std::numeric_limits` static constants for built-in integer, floating, character, and extended integer types, including `char8_t`, `char16_t`, `char32_t`, `__int128`, and `unsigned __int128`.
- `std::ios_base` format flags, open modes, seek directions, stream state bits, callback/index state, and initializer objects.
- Locale category masks (`std::locale::collate`, `ctype`, `monetary`, `numeric`, `time`, `messages`, `all`, `none`) and facet `id` objects and guard variables.
- String static constants such as old-ABI and C++11-ABI `basic_string::npos` and old `_Rep::_S_max_size` entries.
- Version marker objects with size `0`, such as `GLIBCXX_3.4.31`, `GLIBCXX_3.4.34`, `GLIBCXX_3.4.35`, and `CXXABI_FLOAT128`.

Because this is an amd64 target baseline, object sizes such as 8-byte facet ids/TLS pointers, 56/72/80/88-byte vtables or RTTI-bearing layouts, and the 2,440-byte `ctype` tables are part of the ABI contract. Any size change is observable to the ABI checker even if the symbol name and version remain stable.

## Dependencies

This chunk depends on the libstdc++ ABI baseline generation and checking pipeline rather than on in-file code. The file path places it under `libstdc++-v3/config/abi/post/i386-solaris/amd64`, so it is selected for post-processing ABI expectations for the Solaris amd64 configuration. The baseline assumes the target's C++ ABI mangling, linker versioning, ELF/Solaris object model, and libstdc++ symbol-version map all agree with the names and versions recorded here.

The exported names depend on implementations and explicit template instantiations across libstdc++ and libsupc++, including:

- `std::__cxx11` dual-ABI string, stream, locale, and facet implementations.
- Classic `std` locale, stream, string, and strstream implementations retained for old ABI compatibility.
- libsupc++ runtime support for exceptions, RTTI, typeinfo vtables, vector construction/destruction, guard variables, demangling, and allocation APIs.
- C++20/C++23 library components that add wait/notify, format, syncbuf, float16/bfloat16 conversion, and `char8_t`/UTF codecvt ABI entries.
- Platform and compiler support for TLS, `__mbstate_t`, `__float128`, `__int128`, sized deallocation, aligned allocation, and symbol version nodes such as `GLIBCXX_3.4.35` and `CXXABI_FLOAT128`.

Many symbols are C++ ABI duplicates or variants rather than independent source-level APIs. Constructors/destructors appear as base/complete/deleting forms, virtual and non-virtual thunks record ABI entry points produced by inheritance layout, and vtable/typeinfo symbols record object layout and RTTI dependencies that are controlled by the compiler ABI.

## Risks and Edge Cases

- The chunk begins mid-family. Lines immediately before 3508 contain earlier `std::__cxx11::basic_string<wchar_t>` member exports, so interpreting the first visible string constructor group requires the previous chunk.
- Any addition, removal, rename, version-node change, or size change in these records can signal an ABI break or require an intentional baseline update. This is especially sensitive for `OBJECT` and `TLS` entries where the encoded size is part of the check.
- Dual ABI symbols are high risk: old `std::basic_string`/locale entries and new `std::__cxx11` entries coexist. Accidentally moving a symbol between namespaces or version nodes would break consumers built against either ABI.
- The newest visible version nodes (`GLIBCXX_3.4.34`, `GLIBCXX_3.4.35`, `CXXABI_FLOAT128`) imply recent ABI additions. Backporting or target-variant builds must preserve their conditional availability exactly.
- RTTI, vtable, and thunk entries are compiler-layout sensitive. Changes in class hierarchy, virtual functions, exception specifications, visibility, or target ABI settings can alter these records without direct edits to this file.
- `std::numeric_limits` and locale/static constants encode many tiny data objects. They are easy to overlook during manual review but are part of the exported data ABI.
- TLS records for `std::__once_call` and `std::__once_callable` depend on the target TLS model and thread runtime. A platform configuration that changes TLS emission could fail this baseline even if the source API appears unchanged.
- `__float128` and float16/bfloat16 symbols are target capability dependent. The Solaris amd64 baseline expects those exported ABI hooks; disabling or changing floating extension support would affect the symbol set.
- The version marker `OBJECT:0` records are not ordinary data payloads. Treating zero-sized version-node markers as removable dead entries would corrupt the symbol-version contract.

## Unresolved Cross-Chunk References

- The preceding chunk is needed for the full `std::__cxx11::basic_string<wchar_t>` export family because this range starts after several member functions such as `replace`, `reserve`, `_M_create`, `_M_mutate`, and `push_back`.
- The symbol-version map files and ABI test scripts that generate and validate `baseline_symbols.txt` are outside this chunk; they define how `FUNC`, `OBJECT`, and `TLS` records are parsed and compared.
- The source implementations for these exports are spread across libstdc++ string, stream, locale, formatting, synchronization, filesystem, PMR, exception, and libsupc++ runtime files. This chunk lists their ABI presence but not their implementation behavior.
- Earlier or sibling target baselines are needed to determine whether a symbol is specific to Solaris amd64, shared across Solaris variants, or generally present on all libstdc++ targets.
- The line range ends at the file end, so there is no following chunk for continuation. Any merged per-file report should treat this chunk as the terminal ABI inventory section.

