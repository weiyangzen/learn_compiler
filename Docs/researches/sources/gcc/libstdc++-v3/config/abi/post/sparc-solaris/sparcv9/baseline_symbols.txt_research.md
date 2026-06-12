# Research: sources/gcc/libstdc++-v3/config/abi/post/sparc-solaris/sparcv9/baseline_symbols.txt

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_cd34193b2fba_0001: lines 1-3507
- chunk_4100ff41c05b_0002: lines 3508-6099

## Synthesized Findings

### chunk_cd34193b2fba_0001 lines 1-3507

# Chunk Research: chunk_cd34193b2fba_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/sparc-solaris/sparcv9/baseline_symbols.txt`
Line range: 1-3507

## Chunk Role

This chunk is the first 3507 lines of a 6099-line libstdc++ ABI baseline for the SPARC V9 Solaris target. It is not executable source code; it is a machine-readable symbol contract used by libstdc++ ABI checks to compare the exported symbols of a built shared library against the expected target baseline.

Every line in this chunk has the same shape:

`FUNC:<mangled-symbol>@@<version-node>`

All 3507 entries in this range are `FUNC` entries. No `OBJECT`, `TLS`, `COMMON`, or other symbol kinds are visible in this chunk.

## APIs And ABI Surface

The visible API surface is exported function symbols from libstdc++ and libsupc++/C++ ABI support. The entries are stored as mangled names plus ELF symbol version nodes, so the source-of-truth API identity is the raw symbol string, not the demangled display name.

Major exported families visible in this chunk:

- C++20 module initializers for `std` and `std.compat`, versioned `GLIBCXX_3.4.35`, at lines 1-2.
- Transactional-memory clone symbols for standard exception types, including `std::exception`, `std::bad_exception`, `std::logic_error`, `std::runtime_error`, `std::range_error`, `std::domain_error`, `std::length_error`, `std::out_of_range`, `std::overflow_error`, `std::underflow_error`, and `std::invalid_argument`, mostly versioned `GLIBCXX_3.4.22` or `CXXABI_1.3.10`, at lines 3-71.
- `__cxxabiv1` RTTI and exception-matching internals, including type-info destructors and virtual operations such as `__do_catch`, `__do_upcast`, `__do_dyncast`, pointer/function classification, and pointer catch helpers, starting at line 72.
- `__gnu_debug` safe iterator, safe sequence, safe unordered container, and debug error formatter support, starting at line 102.
- `__gnu_parallel::_Settings` getters/setters at lines 121-122.
- `__gnu_cxx` support routines, including atomic add/exchange, pool allocator support, `stdio_sync_filebuf` overloads for `char` and `wchar_t`, verbose terminate handling, and pool/free-list internals, starting at line 123.
- Large blocks of old-ABI `std::basic_string<char>` and `std::basic_string<wchar_t>` members, plus stringbuf/istringstream/ostringstream exports.
- Locale and facet-related exports, including `std::locale`, ctype, collate, codecvt, num_get/num_put, time_get, money_get, and money_put families.
- Newer library feature surfaces such as `std::pmr` memory resources, pool resources, `std::chrono` time-zone database functions/clocks, `std::condition_variable_any`, `std::bad_array_new_length`, and UTF codecvt base classes.
- New C++11 ABI namespace symbols under `std::__cxx11`, especially string streams and `std::__cxx11::basic_string<char>`/`basic_string<wchar_t>` APIs.

Version-node distribution in this chunk is broad. The most common visible nodes are `GLIBCXX_3.4` with 1579 entries, `GLIBCXX_3.4.21` with 947 entries, `GLIBCXX_3.4.26` with 369 entries, and `GLIBCXX_3.4.22` with 69 entries. The chunk also contains C++ ABI nodes from `CXXABI_1.3` through newer increments such as `CXXABI_1.3.17`, plus recent libstdc++ nodes through `GLIBCXX_3.4.35`.

## Control Flow

There is no runtime control flow in this file. Its effective control flow is external and data-driven:

1. libstdc++ build or ABI tooling enumerates exported dynamic symbols for the target library.
2. Tooling normalizes each symbol into kind, mangled name, and version node.
3. The generated symbol set is compared against this baseline.
4. Missing, added, re-versioned, or reclassified symbols become ABI changes or test failures, depending on the surrounding ABI-check policy.

Within the chunk, ordering appears lexical by mangled symbol name. That ordering is significant for stable diffs and deterministic comparison artifacts, even though it does not express execution order.

## State

The state represented here is the expected exported ABI state for `libstdc++-v3/config/abi/post/sparc-solaris/sparcv9`. Each line is an independent ABI assertion:

- symbol kind: always `FUNC` in this chunk
- symbol identity: the exact Itanium C++ ABI mangled name after `FUNC:`
- symbol version: the exact node after `@@`, such as `GLIBCXX_3.4.21` or `CXXABI_1.3`

This chunk preserves several ABI eras at once: original `GLIBCXX_3.4` exports, the C++11 ABI namespace introduced under `std::__cxx11` and heavily versioned around `GLIBCXX_3.4.21`, and later additions through `GLIBCXX_3.4.35`. The coexistence of old `std::basic_string` symbols and `std::__cxx11::basic_string` symbols is intentional ABI compatibility state.

## Dependencies

The baseline depends on multiple external contracts:

- GCC/libstdc++ ABI extraction and comparison scripts that understand `baseline_symbols.txt` format.
- Solaris/SPARC V9 linker and dynamic symbol versioning behavior.
- Itanium C++ ABI mangling conventions for C++ functions, constructors, destructors, thunks, transaction clones, and abi-tagged names.
- libstdc++ symbol version maps defining `GLIBCXX_*` nodes.
- libsupc++/C++ ABI support defining `CXXABI_*` nodes.
- Platform C/C++ runtime types visible in mangled signatures, such as `__FILE`, `__mbstate_t`, `tm`, locale handles, and Solaris-sized integer types.

Consumers should treat raw mangled names as authoritative. Demangling is useful for review, but the baseline comparison depends on exact bytes in this file.

## Risks

- Any accidental edit to a line can silently change the expected ABI for SPARC Solaris, causing false ABI failures or masking real ABI regressions.
- Symbol version suffixes are as important as names. A symbol kept under the wrong `GLIBCXX_*` or `CXXABI_*` node changes the binary compatibility contract.
- Constructor/destructor variants (`C1`, `C2`, `D0`, `D1`, `D2`) look duplicative after demangling but are distinct ABI entries and must not be deduplicated.
- Old and new string ABI symbols coexist. Removing either family would affect compatibility with code built against different libstdc++ ABI modes.
- This is platform-specific. Regenerating from a non-SPARC, non-Solaris, or non-sparcv9 build would likely produce an invalid baseline.
- The chunk contains recent `GLIBCXX_3.4.35` symbols alongside much older nodes, so tooling that assumes monotonic version grouping by line order would be wrong.
- The chunk boundary splits a contiguous `std::__cxx11::basic_string<wchar_t>` constructor/export block. Any per-file synthesis must join the next chunk before drawing conclusions about that API family's full export coverage.

## Unresolved Cross-Chunk References

- Lines 3500-3507 end inside the `std::__cxx11::basic_string<wchar_t, std::char_traits<wchar_t>, std::allocator<wchar_t> >` constructor group. The next chunk begins with additional constructors, destructors, assignment operators, and likely related overloads, so this chunk alone cannot summarize the full `wchar_t` C++11 string export set.
- Non-`FUNC` symbol kinds, if any, are not visible in this range and must be checked in later chunks.
- Whole-file totals and final ABI family coverage require merging all chunks because this range is only 3507 of 6099 lines.
- The role of any later `OBJECT` data symbols, vtables, typeinfo objects, or allocator/static state cannot be inferred from this chunk.


### chunk_4100ff41c05b_0002 lines 3508-6099

# Chunk Research: chunk_4100ff41c05b_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/sparc-solaris/sparcv9/baseline_symbols.txt`  
Line range: 3508-6099

## Scope

This chunk is the tail of the SPARC V9 Solaris libstdc++ ABI baseline symbol list. The file ends at line 6099, so this range covers all remaining entries after line 3507. It contains 2,592 exported ABI records: 1,093 `FUNC` entries from lines 3508-4600, 1,497 `OBJECT` entries from lines 4601-6097, and 2 `TLS` entries at lines 6098-6099.

The entries are not executable source code. They are generated/maintained ABI inventory records consumed by libstdc++ ABI verification tooling. Each record identifies an exported symbol kind, optional object size, mangled symbol name, and symbol version such as `GLIBCXX_3.4`, `GLIBCXX_3.4.21`, `GLIBCXX_3.4.35`, or `CXXABI_1.3`.

## APIs and ABI Surface

The function section starts in the C++11 wide-string ABI surface. It lists `std::__cxx11::basic_string<wchar_t>` constructors, destructors, assignment operators, `operator[]`, and append operators. Most are versioned at `GLIBCXX_3.4.21`; newer visible additions include default-construction helper symbols at `GLIBCXX_3.4.35` and string-view wrapper constructors at `GLIBCXX_3.4.26`.

The largest visible function groups are locale, stream, and string-stream APIs:

- `std::__cxx11::collate_byname`, `messages_byname`, `numpunct_byname`, `time_get_byname`, and `moneypunct_byname` for `char` and `wchar_t`.
- `std::__cxx11::basic_stringbuf`, `basic_stringstream`, `basic_istringstream`, and `basic_ostringstream` for `char` and `wchar_t`, including constructors, destructors, move assignment, `swap`, `str`, seek, buffer pointer, underflow/overflow, and pback hooks.
- `std::__cxx11` locale facets such as `collate`, `messages`, `numpunct`, `time_get`, `money_get`, and `money_put`, plus `std::use_facet` and `std::has_facet` instantiations for both old-ABI and `__cxx11` facet types.
- Classic `std::basic_ios`, stream, file stream, string stream, locale, message, numpunct, time, money, and codecvt-related APIs outside the `__cxx11` namespace.

The function list also includes non-locale library services:

- `std::to_chars` floating-point overloads for `float`, `double`, and extended floating type variants, mostly at `GLIBCXX_3.4.29`.
- `std::from_chars` and format/wait internals, including `std::__format::__do_vformat_to` and `std::__detail` wait/notify helpers at `GLIBCXX_3.4.35`.
- `std::__atomic0::atomic_flag`, free atomic flag functions, and `__once_proxy`.
- `std::__cxx1998::_List_node_base` list-link manipulation symbols.
- `operator new` and `operator delete` overloads, including nothrow, sized, and aligned allocation/deallocation.
- C++ ABI runtime functions such as `__cxa_allocate_exception`, `__cxa_throw`, `__cxa_begin_catch`, `__cxa_guard_acquire`, vector construction/destruction helpers, `__dynamic_cast`, and `__gxx_personality_v0`.

The object section records exported data and metadata:

- Version marker nodes for `CXXABI_*`, `CXXABI_TM_1`, and `GLIBCXX_*`, including the visible `GLIBCXX_3.4.35` node.
- `std::placeholders` objects, many `std::numeric_limits<T>` static constants, locale category constants, `ios_base` format/open/state flags, string `npos` and old string representation constants.
- Standard stream globals such as `std::cin`, `std::cout`, `std::cerr`, `std::clog`, and wide stream equivalents, with SPARC V9 object sizes such as 272 or 280 bytes.
- RTTI artifacts: typeinfo objects (`_ZTI*`), typeinfo names (`_ZTS*`), vtables (`_ZTV*`), and construction vtables (`_ZTT*`) for C++ ABI classes, stream classes, facets, codecvt types, exception types, and `std::pmr::memory_resource`.
- Facet IDs and guard variables (`_ZGV*`) for lazy initialization of locale facet static data.

The final TLS entries export the thread-local once-call state:

- `TLS:8:_ZSt11__once_call@@GLIBCXX_3.4.11`
- `TLS:8:_ZSt15__once_callable@@GLIBCXX_3.4.11`

## Control Flow

There is no in-file control flow. The operational flow is external: ABI generation tools collect exported symbols from a built libstdc++ shared object, normalize each symbol into this `FUNC`, `OBJECT`, or `TLS` format, and compare the generated list against this baseline for the `sparc-solaris/sparcv9` multilib target.

Within this chunk the data is organized by symbol kind. Function exports appear first, object exports begin at line 4601, and TLS exports close the file. ABI checking depends on exact symbol spelling, kind, object size where present, and version tag. A mismatch in any of those fields can indicate an ABI break or an intentional baseline update.

## State and Invariants

The main persistent state represented here is the platform-specific ABI contract for 64-bit SPARC Solaris. Important invariants include:

- Mangled names are the authoritative identity; demangled C++ names are only interpretive aids.
- Symbol version tags are part of the contract. This chunk spans old base versions (`GLIBCXX_3.4`, `CXXABI_1.3`) through newer additions such as `GLIBCXX_3.4.35`.
- Object sizes are target-sensitive ABI data. The same logical symbol can have different size records on other architectures or ABIs.
- Old and new libstdc++ string/list/facet ABIs coexist. This chunk includes both classic `std::` symbols and `std::__cxx11` symbols.
- C++ ABI runtime entries and libstdc++ entries share the same baseline file, so compatibility checks cover both library API and language-runtime ABI.

## Dependencies

This baseline depends on the libstdc++ symbol extraction and ABI comparison machinery elsewhere in `libstdc++-v3/config/abi`. It also depends on the SPARC Solaris V9 build configuration, compiler ABI, linker symbol-versioning support, and the libstdc++ version script/export lists that decide which symbols are visible.

Semantic producers of these symbols are distributed across libstdc++ and libsupc++ sources, including string and string-stream implementation files, locale/facet implementation, iostream initialization, memory resource support, charconv/format/wait internals, allocation operators, exception handling, RTTI, guard variables, and C++ ABI support routines.

The object records depend on target data layout. SPARC V9 pointer size, alignment, vtable layout, typeinfo layout, TLS model, and Solaris linker conventions all affect sizes and symbol availability.

## Risks and Edge Cases

This chunk is highly sensitive to accidental ABI churn. Adding, removing, renaming, hiding, or re-versioning any listed symbol changes the exported contract for this target.

Object-size entries are especially risky for cross-target edits. A change that is correct on one architecture may alter object sizes on SPARC V9 Solaris and require a deliberate baseline update.

The coexistence of old ABI and `std::__cxx11` entries means string, stream, locale, and facet changes can accidentally affect two parallel ABI surfaces. The visible `GLIBCXX_3.4.21` concentration marks the dual-ABI boundary for many `__cxx11` exports.

The chunk includes newer entries at `GLIBCXX_3.4.35`, including format and wait/notify internals. These symbols are easy to overlook because they are mixed into a long, mostly older baseline.

CXXABI and libsupc++ symbols such as exception, RTTI, guard, allocation, and personality routines are runtime-critical. Changes here affect compiled C++ program execution even when no libstdc++ container or iostream API is used directly.

Because the file is generated-style data, manual edits can introduce ordering, kind, size, or version mistakes that pass textual review poorly. Regenerating with the intended ABI tooling is safer than hand-maintaining individual entries.

## Unresolved Cross-Chunk References

The chunk starts at line 3508 in the middle of the full baseline, so earlier function exports for the same file are outside this report. The full per-file analysis must combine those earlier entries with this tail to describe the complete SPARC Solaris V9 ABI surface.

Definitions for the exported functions and objects are not in this file. Their implementations live in libstdc++ and libsupc++ source files outside this baseline.

The generation and comparison workflow for `baseline_symbols.txt` is outside this chunk. Adjacent ABI scripts and make/test rules are needed to describe exactly how this file is produced and validated.

Version-node relationships are only visible as flat `OBJECT:0` records here. The actual version script hierarchy that defines inheritance among `GLIBCXX_*` and `CXXABI_*` versions is external.

No later source lines exist after this range; the unresolved references all point backward to earlier chunks or outward to the ABI tooling and implementation sources.

