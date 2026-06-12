# Research: sources/gcc/libstdc++-v3/config/abi/post/sparc-solaris/baseline_symbols.txt

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_e3e1b18e1b14_0001: lines 1-3507
- chunk_9ab706fba7aa_0002: lines 3508-6041

## Synthesized Findings

### chunk_e3e1b18e1b14_0001 lines 1-3507

# Chunk Research: chunk_e3e1b18e1b14_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/sparc-solaris/baseline_symbols.txt`
Line range: 1-3507

## Purpose And Format

This chunk is the first 3507 lines of the SPARC Solaris libstdc++ ABI baseline symbol list. It is not executable code; it is a generated/maintained ABI contract consumed by libstdc++ ABI comparison tooling. Every line in this range is a `FUNC:` record with an ELF/C++ mangled symbol name and a version node suffix such as `@@GLIBCXX_3.4`, `@@GLIBCXX_3.4.21`, or `@@CXXABI_1.3`.

The line shape is:

```text
FUNC:<mangled-symbol>@@<version-node>
```

No variables, object symbols, TLS symbols, weak-object records, comments, or section markers appear in this chunk.

Observed counts in this range:

- 3507 total records, all with kind `FUNC`.
- 3424 `GLIBCXX_*` records and 83 `CXXABI_*` records.
- The largest version-node groups are `GLIBCXX_3.4` with 1579 records, `GLIBCXX_3.4.21` with 947 records, and `GLIBCXX_3.4.26` with 369 records.
- `GLIBCXX_3.4.35` appears 53 times, mainly for namespace marker/compatibility entries, debug safe-sequence const overloads, old/new string `starts_with` and `ends_with`, and other recent exported additions.

## API Surface Visible In This Chunk

This chunk exposes 3507 function ABI entries. The entries are mostly sorted by mangled name and cover libstdc++ and C++ ABI surfaces including:

- Transactional clone/runtime variants near the start, including `std::logic_error`, `std::runtime_error`, and base exception `what()`/destructor entries with `GLIBCXX_3.4.22` and `CXXABI_1.3.10` tags.
- Namespace-marker/compatibility entries for `std` and `std::compat` at `GLIBCXX_3.4.35`.
- C++ ABI RTTI internals under `__cxxabiv1`, including class, pointer, pointer-to-member, array, function, enum, fundamental, single-inheritance, and vmi type-info destructors and virtual hooks.
- Debug-mode iterator and sequence bookkeeping under `__gnu_debug`, including safe iterator attach/detach, safe sequence detach/revalidate/swap, and unordered-container safe iterator support.
- GNU extension internals under `__gnu_cxx`, including atomic add/exchange helpers, pool allocator internals, stdio-backed file buffers for `char` and `wchar_t`, verbose terminate handling, and free-list helpers.
- Old ABI copy-on-write string symbols for `std::string` and wide string aliases (`Ss`, `SbIw...`), including accessors, search/comparison functions, mutation, constructors, destructors, assignment, and representation internals.
- New C++11 ABI string symbols under `std::__cxx11::basic_string<char>` and `std::__cxx11::basic_string<wchar_t>`, including allocator plumbing, SSO/local-data internals, `string_view` conversions, C++20 `starts_with`/`ends_with`, and constructor overloads.
- Stream and stream-buffer APIs for narrow and wide streams: `basic_ios`, `istream`, `ostream`, file streams, string streams, `basic_streambuf`, `basic_filebuf`, sentry types, extraction/insertion helpers, seek/tell, read/write, pback, underflow, overflow, sync, and swap/move additions.
- Locale, facet, and formatting APIs: `ctype`, `codecvt`, `collate`, `messages`, `numpunct`, `moneypunct`, `time_get`, `time_put`, facet caches, by-name facets, and both old ABI and `std::__cxx11` variants.
- Filesystem APIs introduced around `GLIBCXX_3.4.26`, including `path`, `directory_iterator`, `recursive_directory_iterator`, `filesystem_error`, path operations, status/query operations, copy/remove/rename, current/temp directory path, timestamps, symlinks, permissions, and dual old/new ABI path/string variants.
- Concurrency and utility APIs such as `condition_variable`, `condition_variable_any`, `this_thread::__sleep_for`, `future_error`, future state internals, shared pointer helpers used by filesystem iterators, PMR resources, random device internals, chrono timezone database accessors, and exception pointer ABI entries.

Version tags visible in this chunk include `CXXABI_1.3` through `CXXABI_1.3.17` and `GLIBCXX_3.4` through `GLIBCXX_3.4.35`. The dominant nodes in this range are `GLIBCXX_3.4`, `GLIBCXX_3.4.21`, and `GLIBCXX_3.4.26`, reflecting original ABI, C++11 dual-ABI symbols, and filesystem/string-view-era additions.

## Control Flow

There is no runtime control flow in this file chunk. The effective control flow is in downstream ABI validation tools: they read each record, parse the symbol kind (`FUNC`), symbol identity, and version node, then compare the built shared library's exported symbols against this baseline.

The ordering is meaningful as a stable baseline artifact. Within this chunk the sequence begins with transactional clones and low-level ABI/debug/GNU-extension functions, moves through const member functions and locale facets, then into non-const constructors/mutators for strings, streams, filesystem, exception, locale, and allocator-related classes. The chunk ends mid-family in `std::__cxx11::basic_string<wchar_t>` constructor/mutator records, so later lines are required for a complete view of that type and the rest of the file's symbol categories.

The source file has 6041 total lines; this chunk covers only lines 1-3507. The requested range therefore captures the beginning and middle of the symbol stream, not the complete ABI baseline.

## State And Invariants

The state encoded here is the expected public ABI for libstdc++ on SPARC Solaris:

- Symbol kind is always `FUNC` in this range.
- Each record binds exactly one mangled symbol to exactly one version node.
- The baseline preserves old and new ABI forms side by side, especially old copy-on-write string names and `std::__cxx11` names.
- Several symbols are intentionally implementation-detail exports, such as `_M_*`, `_S_*`, facet cache methods, debug iterator internals, exception pointer internals, and filesystem directory stack shared-pointer helpers.
- Version nodes carry compatibility meaning. Moving a symbol to a different version node or removing one can break ABI checks even if source-level APIs still compile.

This chunk includes both public standard-library APIs and exported implementation support functions. Consumers should treat both as ABI-relevant because the baseline file does.

## Dependencies

This chunk depends on GCC/libstdc++ ABI conventions rather than local executable code:

- It uses Itanium C++ ABI mangling for C++ names, even on the SPARC Solaris target baseline.
- It depends on GNU symbol versioning names `GLIBCXX_*` and `CXXABI_*`.
- It mirrors libstdc++ implementation namespaces and ABI namespaces including `std`, `std::__cxx11`, `std::filesystem`, `std::pmr`, `std::chrono`, `__gnu_cxx`, `__gnu_debug`, and `__cxxabiv1`.
- It is likely consumed by libstdc++ ABI tests and update scripts under the surrounding `config/abi` and testsuite infrastructure, which need full-file context to compare target exports.

## Risks

- Accidental manual edits are high risk: a one-character change in a mangled name or version node can produce false ABI regressions or mask a real ABI change.
- The chunk is platform-specific. Reusing it for a non-SPARC-Solaris target would create incorrect ABI expectations.
- The file contains many implementation-detail symbols that may look private but are still part of the exported baseline. Removing or reclassifying them requires ABI review.
- Dual ABI entries are easy to misinterpret. Old `Ss`/`Sb...` string symbols and `std::__cxx11::basic_string` symbols coexist intentionally.
- The range ends mid-symbol-family, so any analysis limited to this chunk can underreport constructors/destructors, vtables/typeinfo/object records, or later version-node coverage found after line 3507.

## Unresolved Cross-Chunk References

- Lines after 3507 are needed to complete the `std::__cxx11::basic_string<wchar_t>` family that is cut off at the end of this chunk.
- Later chunks are needed to identify whether non-`FUNC` records such as object, typeinfo, vtable, TLS, or weak symbols appear elsewhere in the same baseline file.
- Full-file context is needed to determine duplicate symbol/version pairs, cross-family ordering assumptions, and whether every class family represented here has matching destructor/typeinfo/object records later.
- Surrounding GCC ABI tooling is needed to confirm the exact parser expectations for ordering, duplicate handling, and whether this baseline is generated from `make new-abi-baseline` or manually curated for Solaris.


### chunk_9ab706fba7aa_0002 lines 3508-6041

# Chunk Research: chunk_9ab706fba7aa_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/sparc-solaris/baseline_symbols.txt`
Line range: 3508-6041

## Scope

This chunk is the final segment of the SPARC Solaris libstdc++ ABI baseline symbol list. It is declarative ABI data, not executable C++ source. Each line records an exported dynamic symbol with a kind prefix, optional object/TLS size, mangled symbol name, and symbol version such as `GLIBCXX_3.4.21` or `CXXABI_1.3.14`.

The range contains 2534 entries:

- `FUNC`: 1093 exported functions.
- `OBJECT`: 1439 exported data symbols, version nodes, RTTI records, vtables, VTTs, guard variables, and constants.
- `TLS`: 2 exported thread-local storage symbols.

## APIs And ABI Surface

The chunk starts at line 3508 inside the `std::__cxx11::basic_string<wchar_t>` exported member set. This continues the C++11 ABI namespace surface and includes constructors, assignment operators, element access, concatenation, `basic_stringbuf`, `basic_stringstream`, `basic_istringstream`, and `basic_ostringstream` exports for `char` and `wchar_t`.

Major function families visible in this chunk include:

- C++11 string and string stream APIs: `std::__cxx11::basic_string`, `basic_stringbuf`, `basic_stringstream`, `basic_istringstream`, and `basic_ostringstream`.
- Locale facet APIs: `collate`, `messages`, `numpunct`, `moneypunct`, `time_get`, `money_get`, `money_put`, plus their `*_byname` forms in both legacy `std::` and C++11 `std::__cxx11` ABI namespaces.
- Locale access helpers: explicit `std::has_facet`, `std::use_facet`, and `std::__try_use_facet` instantiations.
- Character conversion APIs: `std::to_chars` for `float`, `double`, and `long double`, plus internal float16 and bfloat16 conversion helpers introduced under newer `GLIBCXX_3.4.31` tags.
- Formatting and wait/notify internals: `std::__format::__do_vformat_to`, locale encoding conversion helpers, `std::__detail::__wait_impl`, `__notify_impl`, and `__wait_until_impl`.
- Runtime and ABI support: `operator new`, `operator delete`, `__cxa_*` exception/guard/vector routines, `__dynamic_cast`, `__gxx_personality_v0`, atomic flag helpers, and `__once_proxy`.

Major object/data families include:

- Symbol version node markers, recorded as `OBJECT:0`, for `CXXABI_*` and `GLIBCXX_*` versions.
- `std::numeric_limits<T>` static data for fundamental types, including boolean flags and exponent/digit constants.
- Locale category constants and facet `id` objects, with matching 8-byte guard variables for lazy initialization.
- RTTI and typeinfo-name records for C++ ABI fundamental types, decimal and extended floating types, `char8_t`, `char16_t`, `char32_t`, `std::exception`, stream classes, locale facets, `std::pmr::memory_resource`, and future/thread support classes.
- Vtables and VTTs for stream buffers, string streams, iostreams, locale facets, moneypunct facets, strstream classes, and `__gnu_cxx` stdio file buffers.
- Prime-list tables for `std::__detail` and `std::tr1::__detail`, each exported as a 1028-byte object.

The two TLS exports at the end are:

- `std::__once_call@@GLIBCXX_3.4.11`
- `std::__once_callable@@GLIBCXX_3.4.11`

These are part of `std::call_once`/once-flag implementation state.

## Control Flow

There is no runtime control flow in this text file. The important ordering is file-format and ABI-check ordering:

- Lines 3508-4600 are `FUNC` entries.
- Lines 4601-6039 are `OBJECT` entries.
- Lines 6040-6041 are `TLS` entries.

Consumers of this baseline compare an actual shared library symbol dump against this ordered list. The effective "flow" is therefore parse-by-line, classify by prefix, compare mangled symbol identity, object size where present, and verify the attached symbol version.

The chunk begins mid-family: earlier lines likely contain the first part of the `std::__cxx11::basic_string<wchar_t>` API. It also ends at the physical end of the file, so the TLS entries close the complete baseline.

## State And Data

State represented here is ABI state rather than program state. The relevant state dimensions are:

- Symbol kind: `FUNC`, `OBJECT`, or `TLS`.
- Object/TLS size: `OBJECT:<size>` and `TLS:<size>` encode exported storage size; common sizes include 1-byte `numeric_limits` flags, 4-byte numeric constants and locale masks, 8-byte RTTI/guards/VTT records, 52/60/64-byte vtables, and 1028-byte prime lists.
- Symbol version: this chunk spans `CXXABI_1.3` through newer `CXXABI_1.3.15`, and `GLIBCXX_3.4` through `GLIBCXX_3.4.35`.
- ABI namespace split: both old `std::basic_string`/stream/facet names and C++11 ABI `std::__cxx11::*` names are exported and versioned separately.
- Platform data-model assumptions: object sizes reflect the SPARC Solaris baseline being recorded; changes in pointer width, ABI flags, compiler configuration, or Solaris linker behavior can change these sizes and symbol sets.

Version distribution in this range is dominated by `GLIBCXX_3.4` and `GLIBCXX_3.4.21`, with newer additions visible at `GLIBCXX_3.4.26`, `.29`, `.31`, `.34`, and `.35`. The newest visible function additions include C++ formatting helpers, wait/notify internals, syncbuf support, and constrained/default-constructor variants for `std::__cxx11::basic_string<wchar_t>`.

## Dependencies

This baseline depends on GCC/libstdc++ ABI conventions and the Solaris/SPARC dynamic linker symbol format used by the libstdc++ ABI-checking machinery. The symbols reference these external domains:

- GNU libstdc++ exported namespace and version scheme: `GLIBCXX_*`.
- C++ ABI runtime namespace and version scheme: `CXXABI_*` and `CXXABI_TM_1`.
- Itanium-style C++ mangling as used by GCC on this target.
- Solaris/SPARC target configuration for symbol availability, object sizes, long-double/floating-type support, TLS layout, and locale/iostream instantiations.
- libstdc++ components for strings, streams, locales, numerics, atomics, futures, threads, memory resources, formatting, character conversion, and exception handling.

## Risks

- Because this is a baseline file, accidental edits are ABI-significant. Adding, deleting, reordering, or changing a symbol version can cause ABI comparison tests to fail or mask a real ABI break.
- The chunk starts mid-class family. Reviewing this chunk alone cannot confirm whether all `std::__cxx11::basic_string<wchar_t>` overloads are present; earlier chunk context is needed.
- Demangling is lossy for exact baseline maintenance. The mangled names in the file are authoritative; demangled descriptions are useful for research but should not replace exact symbol text.
- Object sizes are target-sensitive. The 4-byte TLS records, 8-byte RTTI/guard records, and vtable sizes should not be generalized to other architectures or Solaris variants.
- Version node entries are represented as `OBJECT:0`. They look like data symbols but function as exported version markers in the baseline.
- Newer `GLIBCXX_3.4.31`, `.34`, and `.35` entries are small in count but high risk because they represent recently added ABI surface such as format, wait/notify, and newer string constructor symbols.

## Unresolved Cross-Chunk References

- The first entry at line 3508 is already within the `std::__cxx11::basic_string<wchar_t>` symbol family. The preceding chunk is needed to identify where that family begins and whether related `char` or earlier `wchar_t` string entries are grouped before this range.
- This range references legacy `std::basic_string`, legacy stream classes, and C++11 `std::__cxx11` variants. Earlier chunks likely contain the main definitions and additional overload groups for the legacy ABI side.
- Locale facet families are split across constructor/destructor functions, `has_facet`/`use_facet` helpers, `id` objects, guard variables, RTTI, typeinfo names, and vtables. Full facet coverage requires merging this chunk with earlier symbol ranges.
- The `OBJECT:0` version node list includes versions that may have function/object entries in other chunks. A per-file merge should reconcile which version nodes are used only here versus across the full baseline.
- The two TLS `std::call_once` state symbols depend on `__once_proxy`, atomic flag helpers, and threading support symbols that appear earlier in this chunk and may have related mutex/condition-variable exports in earlier chunks.

