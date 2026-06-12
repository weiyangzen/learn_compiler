# Research: sources/gcc/libstdc++-v3/config/abi/post/sparc64-linux-gnu/32/baseline_symbols.txt

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_63572d478c04_0001: lines 1-3513
- chunk_7e22f8961128_0002: lines 3514-6079

## Synthesized Findings

### chunk_63572d478c04_0001 lines 1-3513

# Chunk Research: chunk_63572d478c04_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/sparc64-linux-gnu/32/baseline_symbols.txt`
Line range: 1-3513

## Scope

This chunk is the first 3,513 lines of the SPARC64 GNU/Linux 32-bit libstdc++ ABI baseline symbol manifest. It is generated/reference ABI data, not executable C++ source. The full file has 6,079 lines, so this chunk covers the leading function-symbol portion and stops inside a contiguous `std::__cxx11::basic_string<wchar_t>` overload group.

Every visible record in this range is a `FUNC:` entry. Each line names one exported C++ function symbol using Itanium ABI mangling and binds it to an ELF symbol version, for example `@@GLIBCXX_3.4`, `@@GLIBCXX_3.4.21`, `@@GLIBCXX_3.4.35`, or `@@CXXABI_1.3`. A double `@@` marks the default exported version. Any single `@` compatibility aliases in the range are ABI-significant and must not be normalized away.

## APIs And Symbol Families

The chunk exposes 3,513 expected function exports. No `OBJECT:`, TLS, typeinfo-object, vtable, or version-node marker records appear in this range.

Major API families visible in this chunk:

- C++20 module initializer symbols for `std` and `std.compat`, versioned at `GLIBCXX_3.4.35`.
- Transaction-memory clone symbols prefixed `_ZGTt`, including clones for `std::exception`, `std::bad_exception`, `std::logic_error`, `std::runtime_error`, and derived exception constructors/destructors.
- C++ ABI runtime support under `__cxxabiv1`, including type-info class destructors and virtual helper methods for catch, upcast, dynamic cast, pointer catch, function-type checks, and pointer-type checks.
- GNU implementation namespaces: `__gnu_debug` safe iterator/sequence/unordered-container bookkeeping and error formatting, `__gnu_parallel::_Settings`, and `__gnu_cxx` atomics, pool allocator internals, `stdio_sync_filebuf`, verbose terminate handling, and free-list helpers.
- Legacy string ABI symbols for `std::string` and `std::wstring` mangled as `Ss` and `SbIw...`, including iterator access, capacity, search, compare, substring, append, insert, replace, constructors, destructors, and copy-on-write `_Rep` internals.
- New C++11 ABI strings under `std::__cxx11::basic_string<char>` and the first part of `std::__cxx11::basic_string<wchar_t>`, including small-string/internal allocation helpers, construction helpers, string-view wrappers, `starts_with`, `ends_with`, `reserve`, mutation, assignment, and replacement overloads.
- Stream and file APIs, including `basic_ios`, `basic_istream`, `basic_ostream`, `basic_iostream`, `basic_streambuf`, `basic_filebuf`, fstreams, string buffers, string streams, sentry objects, seek/read/write/flush/putback operations, and deprecated `strstream` support.
- Locale and facet APIs, including `locale`, locale implementation helpers, `ctype`, `codecvt`, `collate`, `messages`, `numpunct`, `moneypunct`, `money_get`, `money_put`, `num_get`, `num_put`, `time_get`, `time_put`, by-name facets, and internal locale cache types.
- Filesystem exports under both `std::filesystem` and `std::filesystem::__cxx11`, including path observers, path decomposition, directory iterators, recursive directory iterators, `filesystem_error`, status and file operations, canonicalization, copy, permissions, symlink, remove, rename, resize, current path, and space queries.
- Concurrency, time, random, and memory-resource exports, including thread/future/condition-variable internals, atomic futex helpers, clocks, chrono timezone database observers, `std::random_device`, `std::error_category`, and `std::pmr` memory-resource and pool-resource operations.

## Version Tags And ABI State

This range records historical ABI state through symbol-version tags. The visible distribution is dominated by:

- `GLIBCXX_3.4`: 1,610 entries.
- `GLIBCXX_3.4.21`: 919 entries, mostly dual-ABI C++11 string, stream, locale, and exception-related exports.
- `GLIBCXX_3.4.26`: 368 entries, including filesystem and string-view-era additions.
- `GLIBCXX_3.4.22`: 69 entries, including transaction clone and exception-family additions.
- `GLIBCXX_3.4.35`: 53 entries, including module initializer symbols, new string members, and newer debug iterator const overloads.
- `CXXABI_1.3`: 48 entries, with additional CXXABI nodes through `CXXABI_1.3.17`.

The state represented here is declarative ABI state: exact symbol spelling, symbol kind, version node, and default-versus-compatibility binding. For this `sparc64-linux-gnu/32` baseline, 32-bit target ABI details are visible in manglings that use `j` for 32-bit unsigned sizes in many string and stream signatures.

## Control Flow

There is no runtime control flow in this text file. The operational flow is external to the manifest:

1. The libstdc++ testsuite locates the target-specific baseline under `config/abi/post/sparc64-linux-gnu/32`.
2. `extract_symvers` extracts exported symbols and version bindings from the newly built `libstdc++.so`.
3. The `abi_check` utility compares the extracted current symbols against this `baseline_symbols.txt` data.
4. Missing, added, renamed, resized, or re-versioned symbols are reported as ABI drift unless a deliberate baseline update is made.

Within the file, ordering is still important for maintainability and stable generated diffs. Symbols are grouped by generated sort order over mangled names, so source-level families are spread across the chunk and can cross chunk boundaries.

## Dependencies

- Depends on GCC/libstdc++ ABI-check infrastructure, including `testsuite/libstdc++-abi/abi.exp`, `testsuite/Makefile.am` targets such as `baseline_symbols` and `new-abi-baseline`, and the `scripts/extract_symvers` pipeline.
- Depends on GNU ELF symbol versioning and libstdc++/libsupc++ version maps assigning `GLIBCXX_*`, `CXXABI_*`, and related version nodes.
- Depends on Itanium C++ ABI mangling as used by GCC for SPARC GNU/Linux targets.
- Depends on the SPARC64 GNU/Linux 32-bit target ABI: pointer and `size_t` widths, `wchar_t` ABI, calling conventions, vtable/RTTI layout choices, glibc `FILE`/locale interactions, and Linux filesystem/thread/futex interfaces.
- Depends on libstdc++ dual ABI policy. Legacy COW string exports and `std::__cxx11` exports coexist and must remain independently versioned.
- Source implementations for the represented symbols live outside this manifest in libstdc++ and libsupc++ string, stream, locale, filesystem, exception, RTTI, threading, PMR, and GNU extension sources.

## Risks

- Manual edits are high risk because the file is exact ABI reference data. A typo in the mangled name, `FUNC:` prefix, or version suffix can create false ABI failures or hide real ABI regressions.
- Changing `@` to `@@`, or the reverse, changes default-version semantics even when the mangled function name is unchanged.
- Internal-looking exports such as `_M_*`, `_S_*`, locale caches, debug iterator helpers, and allocator-pool helpers are still part of the checked dynamic ABI once listed here.
- Deduplicating demangled duplicates is unsafe. Constructors, destructors, overloads, old/new ABI variants, transaction clones, and compatibility-version aliases may look similar but encode distinct ABI commitments.
- Copying entries from another architecture baseline is unsafe. The `sparc64-linux-gnu/32` directory represents a 32-bit ABI variant under SPARC64, and manglings/object sizes/version coverage can diverge from both 64-bit SPARC and other 32-bit Linux targets.
- The chunk boundary splits the new-ABI wide-string `replace` overload sequence, so this chunk alone cannot validate complete `std::__cxx11::basic_string<wchar_t>` coverage.

## Unresolved Cross-Chunk References

- Line 3513 is `std::__cxx11::basic_string<wchar_t>::replace` with mutable wide-character iterators and a `wchar_t*` range. Lines 3514 and later continue the same wide-string replacement overload family, followed by reserve, mutation, constructors, assignment, concatenation, and later symbol groups.
- Later chunks are needed for all non-function ABI records in this file, including any exported objects, RTTI/typeinfo names, vtables, facet IDs, guard variables, and version-node markers.
- Whole-file version distribution and namespace coverage require merging this report with `chunk_7e22f8961128_0002`.
- Intentional placement of newer entries such as `GLIBCXX_3.4.35` and `CXXABI_1.3.17` depends on version-script context outside this baseline file.


### chunk_7e22f8961128_0002 lines 3514-6079

# Chunk Research: chunk_7e22f8961128_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/sparc64-linux-gnu/32/baseline_symbols.txt`
Line range: 3514-6079

## Scope

This chunk is the tail of the SPARC64 GNU/Linux 32-bit libstdc++ ABI baseline symbol list. It begins in the middle of the `std::__cxx11::basic_string<wchar_t>` function set and runs through the end of the file at line 6079. The visible records are generated ABI inventory rows, not C++ implementations.

The chunk contains 2,566 symbol records: 1,129 `FUNC` rows, 1,437 `OBJECT` rows, and 54 zero-sized version-node `OBJECT:0:` rows. The dominant exported versions are `GLIBCXX_3.4` and `GLIBCXX_3.4.21`, with later additions through `GLIBCXX_3.4.35` and C++ ABI nodes through `CXXABI_1.3.15` plus `CXXABI_TM_1`.

## APIs And Data Contract

Each row is part of the ABI checking contract for this target:

- `FUNC:<mangled-name>@@<version>` records an exported function symbol and its default symbol version.
- `OBJECT:<size>:<mangled-name>@@<version>` records an exported object/data symbol with its expected byte size on the 32-bit SPARC ABI.
- `OBJECT:0:<version-node>` records exported version nodes such as `GLIBCXX_3.4.35`, `CXXABI_1.3.15`, and `CXXABI_TM_1`.

The main visible API families are:

- C++11 ABI string and string stream symbols under `std::__cxx11`, including wide-string `replace`, `reserve`, constructors/destructors, assignments, `basic_stringbuf`, `basic_stringstream`, `basic_istringstream`, and `basic_ostringstream`.
- C++11 locale facet symbols for `collate`, `messages`, `numpunct`, `moneypunct`, `time_get`, `money_get`, and `money_put`, including by-name variants and explicit `has_facet`, `use_facet`, and `__try_use_facet` instantiations.
- Legacy pre-C++11 ABI stream, string, locale, facet, iostream, `strstream`, and operator overload symbols, preserving compatibility beside the newer `std::__cxx11` namespace exports.
- Runtime support APIs from libsupc++/CXXABI, including allocation/deallocation operators, exception runtime entry points such as `__cxa_throw`, guard functions, vector construction/destruction helpers, `__dynamic_cast`, `__gxx_personality_v0`, RTTI/typeinfo objects, VTTs, vtables, and typeinfo names.
- Library helper APIs for error throwing, red-black tree operations, stream insertion/extraction helpers, `to_chars`/`from_chars` floating conversions, category singletons, atomics, futures/threading support, and initialization helpers.

## Control Flow

The text file has no executable control flow. Its operational flow comes from downstream ABI comparison tooling: parse each record, classify it by row kind, symbol name, object size, and version tag, compare the produced libstdc++.so symbol table for this target against the baseline, and flag additions, removals, size changes, or version changes.

Within the chunk, function rows run from line 3514 through line 4642. Object and version-node rows begin at line 4643 and continue to EOF. This ordering is significant for stable generated diffs but should not be treated as semantic call order.

The visible function section follows broad library groups: final C++11 wide string members, C++11 locale and stringstream members, legacy stream and locale members, explicit template instantiations, memory allocation and CXXABI runtime functions. The object section then lists version nodes, booleans and integer constants, RTTI/typeinfo/vtables/VTTs, facet IDs, guard variables, and platform-sized data objects.

## State

The persistent state represented by this chunk is the expected exported ABI surface for `libstdc++-v3/config/abi/post/sparc64-linux-gnu/32`. Important visible state includes:

- Dual ABI coverage: both old `std::basic_string`/stream symbols and `std::__cxx11` symbols are present. This captures the libstdc++ dual ABI boundary introduced at `GLIBCXX_3.4.21`.
- Version evolution: `GLIBCXX_3.4` appears heavily for long-standing exports, `GLIBCXX_3.4.21` for C++11 ABI exports, `GLIBCXX_3.4.26` for filesystem/codecvt and default constructors, `GLIBCXX_3.4.29` for stringstream allocator/move string overloads and floating `to_chars`/`from_chars`, `GLIBCXX_3.4.31` for facet access helpers and extended floating conversions, and `GLIBCXX_3.4.35` for newer string/default-construction and syncbuf support.
- Target object sizes: object records include 1-byte `numeric_limits` flags and lock tag objects, 4-byte constants and facet IDs, 8-byte typeinfo pointers/guards/VTTs, 20-byte vtables on this 32-bit ABI, and larger typeinfo-name strings or vtables up to 1028 bytes.
- RTTI and exception state: the chunk exposes fundamental CXXABI typeinfo/typeinfo-name objects, exception category/typeinfo objects, vtables for standard exceptions, and future/thread/filesystem exception support.
- Locale state: locale category masks, facet IDs, facet guard variables, vtables, by-name facet typeinfo, and `moneypunct` static `intl` flags are exported for both narrow and wide character variants.

## Dependencies

This chunk depends on the libstdc++ ABI baseline generation format used by GCC's `make check-abi` flow and related scripts. Consumers need to understand Itanium C++ ABI mangling, ELF symbol versioning, and the 32-bit SPARC object-size expectations encoded in `OBJECT:<size>`.

The listed symbols depend semantically on several libstdc++ and libsupc++ subsystems:

- `std::__cxx11` dual ABI implementation for strings, string streams, and locale facets.
- iostream, locale, monetary/time formatting, codecvt, filesystem, future, thread, regex, and `charconv` library components.
- CXXABI runtime support for exceptions, RTTI, dynamic casting, array allocation helpers, guard variables, and personality routines.
- Target ABI rules for object sizes, vtable layout, typeinfo layout, thunks, and symbol version attachment.

The file does not include generation metadata or comments in this chunk; provenance such as compiler version, configure flags, and the ABI checker invocation must be resolved from surrounding repository scripts or earlier file/chunk context.

## Risks And Edge Cases

The chunk starts mid-family at `basic_string<wchar_t>::replace`, so any report or merger that treats this chunk as a complete family boundary will undercount the wide-string API. Earlier lines contain the preceding `std::__cxx11::basic_string` symbols.

Symbol versions are part of the API. Moving a symbol between `GLIBCXX_3.4`, `GLIBCXX_3.4.21`, newer `GLIBCXX_3.4.*`, or `CXXABI_*` nodes is an ABI change even when the mangled symbol text remains present.

Object size is target-specific and high risk on this 32-bit ABI. A size change for vtables, RTTI, facet IDs, `numeric_limits` constants, or typeinfo-name objects can indicate layout, configuration, or compiler emission drift. The many 1-byte and 4-byte constants are particularly easy to mishandle if a parser assumes object symbols have pointer-sized storage.

The zero-sized `OBJECT:0:` version-node rows are not real data symbols. Treating them as missing objects or stripping them during normalization would corrupt ABI version coverage.

Dual ABI symbols intentionally duplicate apparent functionality across `std::basic_string` and `std::__cxx11::basic_string`. Deduplicating by demangled base name, or comparing only demangled names without ABI tags, would hide real ABI requirements.

The CXXABI entries are intertwined with libstdc++ baseline checking even though many names begin with `__cxa` or relate to RTTI. A consumer scoped only to `std::` exports would miss required runtime symbols such as `__cxa_throw`, `__dynamic_cast`, allocation operators, and fundamental typeinfo objects.

## Unresolved Cross-Chunk References

Lines before 3514 contain the beginning of this same baseline file, including earlier `std::__cxx11::basic_string` members and preceding ABI families. They are needed to reconstruct complete per-class and per-component symbol coverage.

This chunk reaches EOF at line 6079, so there is no following same-file chunk. The unresolved references are backward only: whole-file synthesis must merge this report with earlier chunk reports for the first half of the baseline and must not infer full-file counts from the 2,566 records visible here alone.

The exact source of each symbol in libstdc++ implementation files is not visible from this generated baseline. Mapping rows back to implementation units requires cross-reference with libstdc++ sources, version scripts, and target build output outside this chunk.

