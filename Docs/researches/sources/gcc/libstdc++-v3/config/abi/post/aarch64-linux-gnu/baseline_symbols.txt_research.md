# Research: sources/gcc/libstdc++-v3/config/abi/post/aarch64-linux-gnu/baseline_symbols.txt

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_bb5e4fb80233_0001: lines 1-3513
- chunk_41b6081927d4_0002: lines 3514-6149

## Synthesized Findings

### chunk_bb5e4fb80233_0001 lines 1-3513

# Chunk Research: chunk_bb5e4fb80233_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/aarch64-linux-gnu/baseline_symbols.txt`
Line range: 1-3513

## Scope

This chunk is the first 3513 lines of the AArch64 GNU/Linux libstdc++ ABI baseline symbol list. It is data consumed by ABI comparison tooling, not executable C++ implementation. Every line in this range is a `FUNC:` entry, naming one exported function symbol plus its ELF symbol version, such as `GLIBCXX_3.4`, `GLIBCXX_3.4.21`, `GLIBCXX_3.4.35`, or `CXXABI_1.3.*`.

The file as a whole has 6149 lines, so this chunk covers the leading 57% of the baseline and stops mid-family inside new-ABI wide string replacement symbols.

## APIs And Symbol Families

The chunk exposes 3513 function symbols. No `OBJECT:`, `TLS:`, or other non-function symbol records appear in this range.

Major API families visible here:

- C++ ABI/runtime support: `__cxxabiv1` RTTI type-info classes, `std::type_info` helpers, `std::__exception_ptr::exception_ptr`, `bad_*` exception types, `nested_exception`, and transaction clones for exception operations.
- GNU extensions and debug support: `__gnu_cxx` atomics, pool allocators, `stdio_sync_filebuf`, verbose terminate/free resources, `__gnu_debug` safe iterator and safe sequence bookkeeping, and `__gnu_parallel::Settings`.
- Legacy COW strings and new `__cxx11` strings: old `std::string`/`std::wstring` manglings (`Ss`, `SbIw...`) and new ABI `std::__cxx11::basic_string<char/wchar_t>` const accessors, constructors, mutators, `string_view` conversions, `starts_with`, `ends_with`, `reserve`, and internals such as `_M_create`, `_M_mutate`, `_S_copy`, and `_S_move`.
- I/O and stream APIs: `basic_ios`, `basic_istream`, `basic_ostream`, `basic_iostream`, `basic_streambuf`, file buffers, string buffers, string streams, fstreams, deprecated `strstream`, sentry objects, formatted/unformatted input-output, and wide-character counterparts.
- Locale and codecvt APIs: `locale`, locale implementation internals, `ctype`, `collate`, `codecvt`, `messages`, `numpunct`, `moneypunct`, `time_get`, `time_put`, by-name facets, and caches for numeric, monetary, and time punctuation data.
- Filesystem APIs: `std::filesystem` and `std::filesystem::__cxx11` path operations, status/query functions, directory iterators, recursive directory iterators, errors, canonicalization, file operations, permissions, symlinks, and dual overloads for old/new string ABI paths.
- Concurrency and timing APIs: `thread`, `condition_variable`, `condition_variable_any`, `future` state internals, `this_thread::__sleep_for`, atomic futex helpers, clocks, and C++20 chrono timezone database APIs.
- PMR APIs: `std::pmr::memory_resource`, default resource accessors, synchronized/unsynchronized pool resources, and monotonic buffer resource operations.

Approximate counts by text match inside the chunk: 855 `__cxx11` symbols, 605 new-ABI `basic_string` symbols, 428 legacy string symbols, 740 stream-related symbols, 820 locale/codecvt-related symbols, 280 filesystem symbols, 49 thread/future/condition/atomic-futex symbols, 28 chrono symbols, 26 PMR symbols, 99 ABI/exception-related symbols, and 35 debug-mode symbols.

## Control Flow

There is no runtime control flow in this file. The operational flow is external and data-driven:

1. libstdc++ build/test tooling generates or reads exported symbols for the target shared library.
2. The ABI checker compares those actual exports against this baseline.
3. Each line is interpreted independently as a required exported function symbol with a required symbol-version binding.
4. Differences imply ABI additions, removals, or versioning regressions for the `aarch64-linux-gnu` target.

Ordering is nevertheless meaningful for maintenance because it is the normalized order produced by the ABI baseline generation pipeline. The chunk begins with namespace/module initializer-like symbols and transaction clones, proceeds through ABI/runtime, debug, locale/string/stream/filesystem families, and ends in the middle of new-ABI `std::__cxx11::basic_string<wchar_t>` mutating overloads.

## State And Data Model

The state represented here is ABI state, not program memory state:

- Symbol identity is the mangled C++ name after `FUNC:`.
- Symbol kind is fixed as function for all 3513 records.
- Version identity is the suffix after `@@` or `@`. Double-at marks the default version, while single-at marks a non-default compatibility version.
- Compatibility history is encoded by the mix of `GLIBCXX_3.4` through `GLIBCXX_3.4.35` and `CXXABI_1.3` through `CXXABI_1.3.17`.
- Dual ABI state is visible through old `std::string`/`std::wstring` symbols and new `std::__cxx11` symbols coexisting in the same target baseline.

Version distribution in this chunk is dominated by `GLIBCXX_3.4` with 1610 entries and `GLIBCXX_3.4.21` with 919 entries. Other notable counts include `GLIBCXX_3.4.26` with 368 entries, `GLIBCXX_3.4.35` with 53 entries, `GLIBCXX_3.4.9` with 51 entries, `CXXABI_1.3` with 48 entries, and `GLIBCXX_3.4.11`/`3.4.15` with 42 entries each.

## Dependencies

The baseline depends on GCC/libstdc++ symbol naming and versioning conventions:

- It assumes Itanium C++ ABI mangling on AArch64 GNU/Linux.
- It depends on libstdc++ version-script names such as `GLIBCXX_3.4.*` and libsupc++/C++ ABI version names such as `CXXABI_1.3.*`.
- It reflects target ABI choices for `aarch64-linux-gnu`, including `long`/pointer sizes, `wchar_t` ABI, `pthread_mutex_t` references, glibc FILE/locale structures, and Linux filesystem/thread/futex interfaces.
- It is tied to libstdc++ dual ABI support, so compatibility depends on both old COW-string symbols and new `std::__cxx11` symbols remaining versioned as listed.

## Risks

- Removing or renaming any line in this chunk can falsely approve or falsely reject ABI changes for AArch64 libstdc++.
- Changing `@@` default versions to single `@` compatibility versions, or vice versa, is a high-risk ABI change even when the mangled function name stays the same.
- The chunk contains many internal-looking exports (`_M_*`, `_S_*`, facet caches, filebuf internals, shared_ptr helpers). They are still part of the checked exported ABI once listed here.
- Dual ABI symbols are easy to confuse: old `Ss`/`SbIw...` string exports and new `std::__cxx11::basic_string` exports often expose similar operations under different manglings and version tags.
- Some symbols are compatibility aliases with multiple version entries, for example older and newer versions of stream/string helpers. Deduplicating by demangled name alone would lose ABI-version information.
- The file is generated/baseline data. Manual edits risk drifting from actual target library exports unless regenerated through the libstdc++ ABI tooling.

## Unresolved Cross-Chunk References

- Line 3513 ends at `std::__cxx11::basic_string<wchar_t>::replace(...)` overloads. The remaining wide-string replacement, reserve, mutation, constructor, assignment, and concatenation symbols continue in the next chunk starting at line 3514.
- Object symbols, vtables, typeinfo objects, iostream globals, locale ids, and later function families are outside this chunk and must be covered by subsequent chunks.
- This chunk references implementation families whose definitions live elsewhere in libstdc++ sources, including filesystem, locale facets, stream buffers, strings, threading, PMR, and C++ ABI runtime code. This baseline alone does not reveal implementations, only exported ABI commitments.
- Any merged per-file report should reconcile this chunk's function-only coverage with later chunks that may introduce non-function symbols and additional version-distribution data.


### chunk_41b6081927d4_0002 lines 3514-6149

# Chunk Research: chunk_41b6081927d4_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/aarch64-linux-gnu/baseline_symbols.txt`  
Line range: 3514-6149

## Scope

This chunk covers the final 2,636 lines of the AArch64 GNU/Linux libstdc++ ABI baseline symbol manifest. The file ends at line 6149, so this range is the tail of the baseline. It is not C++ source code; it is a generated/reference symbol list used by libstdc++ ABI checks to compare actual shared-library exports against the expected AArch64 baseline.

The chunk starts mid-symbol-family inside `std::__cxx11::basic_string<wchar_t>` overloads and then proceeds through the remaining function exports, C++ ABI runtime exports, version-node pseudo-objects, data objects, RTTI/typeinfo names, vtables, VTTs, facet IDs, and guard variables.

## APIs And ABI Surface

Each line records one expected exported dynamic symbol. Visible line formats are:

- `FUNC:<mangled-symbol>@@<version>` for exported functions.
- `OBJECT:<size>:<mangled-symbol-or-version-node>@@<version>` for exported objects, RTTI artifacts, vtables, guard variables, static data, and zero-sized version-node markers.

The chunk contains 1,129 `FUNC` entries and 1,507 `OBJECT` entries. Important exported API families visible here include:

- C++11 ABI string and stream types in namespace `std::__cxx11`, including `basic_string<wchar_t>`, `basic_stringbuf`, `basic_stringstream`, `basic_istringstream`, and `basic_ostringstream` overloads for `char` and `wchar_t`.
- Locale/facet families in both the new `std::__cxx11` ABI namespace and older `std` ABI namespace: `collate`, `collate_byname`, `messages`, `messages_byname`, `numpunct`, `numpunct_byname`, `moneypunct`, `moneypunct_byname`, `money_get`, `money_put`, `time_get`, and `time_get_byname`.
- I/O and formatting APIs: stream insertion/extraction overloads, `std::ios_base` operations, manipulators such as `setbase`, `setfill`, `setiosflags`, `setprecision`, `setw`, and `resetiosflags`, string concatenation overloads, `std::complex` stream operators, and `std::__format` helpers.
- Library internals that are nevertheless ABI-visible: string buffer pointer-transfer helpers, list node operations, atomic wait/notify helpers, `std::__detail::__wait_impl`, `std::__detail::__notify_impl`, and `std::__detail::__wait_until_impl`.
- Allocation and deallocation operators, including ordinary, nothrow, sized, and aligned `operator new`/`operator delete` forms.
- Itanium C++ ABI runtime entry points: `__cxa_*` exception/guard/vector APIs, `__dynamic_cast`, `__gxx_personality_v0`, and `__cxa_demangle`.
- Data/metadata objects: typeinfo (`_ZTI...`), typeinfo names (`_ZTS...`), vtables (`_ZTV...`), VTTs (`_ZTT...`), locale category masks, `ios_base` flags, facet IDs, guard variables for facet IDs, string `npos`, legacy string `_Rep::_S_max_size`, and error/future category singletons.

Symbol versions visible in this chunk span `GLIBCXX_3.4` through `GLIBCXX_3.4.35`, plus `CXXABI_1.3` through newer `CXXABI_1.3.x` versions and `CXXABI_TM_1`. The most common versions in this range are `GLIBCXX_3.4`, representing long-standing ABI surface, and `GLIBCXX_3.4.21`, representing the C++11 ABI namespace additions.

## Control Flow

There is no executable control flow in this file. Runtime control flow belongs to the libstdc++ and libsupc++ implementations that define these symbols, not to the baseline manifest.

The operational flow implied by this chunk is the ABI-check flow:

1. Build or inspect the target libstdc++ shared library for AArch64 GNU/Linux.
2. Extract exported dynamic symbols with their symbol kind, object size where applicable, mangled name, and symbol version.
3. Compare the extracted result against `baseline_symbols.txt`.
4. Treat missing, extra, resized, renamed, or re-versioned symbols as ABI drift unless an intentional baseline update accompanies a library ABI change.

Within the chunk, entries are sorted/grouped by symbol spelling and kind rather than by source file. Functions appear first through line 4642; object entries follow from line 4643 to the end. Object entries are additionally grouped by object size because the ABI checker records object byte sizes as part of the baseline.

## State And Invariants

- The baseline is declarative state: it captures the expected exported ABI for this target triple after a known-good libstdc++ build.
- Function entries are identified by mangled name plus symbol version. A source-level overload change is visible here only if it changes the exported mangled symbol or version.
- Object entries include an expected size field. Size changes to RTTI, vtables, facet IDs, category masks, or exported static data are ABI-significant in this baseline.
- Zero-sized `OBJECT:0:<version-node>@@<same-version>` lines are version-node markers, not ordinary C++ objects. They preserve the set of exported version namespaces such as `GLIBCXX_3.4.35` and `CXXABI_1.3.17`.
- Constructor/destructor symbols appear in multiple ABI forms (`C1`, `C2`, `D0`, `D1`, `D2`) and must not be deduplicated by demangled display name.
- The file stores mangled names. Demangling is useful for research, but any automated comparison must use the exact mangled text and version tags.
- This final chunk includes the end of file, so there is no following chunk needed to resolve trailing entries.

## Dependencies

- The manifest belongs to `libstdc++-v3/config/abi/post/aarch64-linux-gnu`, so it is target-specific for the AArch64 GNU/Linux ABI baseline.
- It depends on the libstdc++ ABI-check tooling that reads baseline symbol files and compares them with symbols extracted from built shared libraries.
- The represented symbols come from libstdc++ and libsupc++ implementation areas: strings, streams, locales, facets, formatting, atomics, containers, exception runtime support, RTTI, allocation, and Itanium C++ ABI support.
- The version tags depend on libstdc++ and CXXABI version scripts. Any source implementation change must be coordinated with those scripts and with this baseline when it changes exported ABI.
- The object-size entries depend on target ABI details such as pointer size, vtable layout, RTTI layout, locale/facet object layout, and AArch64 code model assumptions.

## Risks

- Manual edits are high risk. The file is large, sorted, and exact; a single mangled-character, version-tag, or object-size typo can make ABI tests fail or hide a real ABI regression.
- The chunk starts in the middle of `std::__cxx11::basic_string<wchar_t>` exports. Whole-family completeness for that type cannot be assessed from this chunk alone.
- Demangled duplicate-looking entries are often distinct ABI symbols, especially constructors, destructors, thunks, old/new ABI namespace variants, and overloads differing only by allocator/openmode/rvalue-reference signatures.
- Object sizes are architecture-sensitive. Copying size fields from another target baseline would be wrong even if the symbol names match.
- `GLIBCXX_3.4.35` entries show newer ABI additions, including default-constructor constraint symbols, atomic wait/notify helpers, and format helpers. Removing or re-versioning these would break consumers built against newer libstdc++.
- The object tail contains many RTTI, vtable, VTT, typeinfo-name, facet-id, and guard-variable exports. These are easy to overlook because they are metadata rather than ordinary callable APIs, but they are part of the dynamic ABI contract.
- Old ABI (`std::basic_string`/`std::basic_stringstream`) and new ABI (`std::__cxx11::*`) symbols coexist. Treating one family as a replacement for the other would incorrectly drop compatibility symbols.

## Unresolved Cross-Chunk References

- Lines before 3514 contain the earlier part of this file, including the start of the `std::__cxx11::basic_string<wchar_t>` family that this chunk continues. Full per-file research must merge with the prior chunk to describe the complete function-symbol set.
- Source implementations for the listed exports live outside this baseline file. The chunk identifies ABI surface but not function bodies for strings, streams, locales, allocation, atomics, formatting, exceptions, RTTI, or vtables.
- Version-script definitions that assign `GLIBCXX_*` and `CXXABI_*` tags are not visible here. Cross-checking intentional version placement requires the relevant libstdc++/libsupc++ version maps.
- The ABI-check driver and symbol-extraction commands are outside this range. This chunk infers their use from the baseline format and directory placement.

