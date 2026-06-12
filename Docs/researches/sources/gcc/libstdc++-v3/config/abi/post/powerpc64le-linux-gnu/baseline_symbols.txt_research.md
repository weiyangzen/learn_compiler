# Research: sources/gcc/libstdc++-v3/config/abi/post/powerpc64le-linux-gnu/baseline_symbols.txt

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_81919ab05c02_0001: lines 1-3259
- chunk_8703ea05a18e_0002: lines 3260-6736

## Synthesized Findings

### chunk_81919ab05c02_0001 lines 1-3259

# Chunk Research: chunk_81919ab05c02_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/powerpc64le-linux-gnu/baseline_symbols.txt`  
Line range: 1-3259

## Scope And Role

This chunk is the opening segment of the PowerPC64 little-endian GNU/Linux libstdc++ ABI baseline. It is not implementation code; it is a sorted symbol manifest used by the libstdc++ ABI testsuite to compare the exported dynamic symbols of a freshly built library against the platform baseline.

All 3,259 visible records are `FUNC:` entries. Each line records an exported function-like dynamic symbol and its ELF symbol-version binding, for example `@@GLIBCXX_3.4`, `@@GLIBCXX_3.4.21`, `@@CXXABI_1.3`, `@@GLIBCXX_LDBL_3.4`, or `@@GLIBCXX_IEEE128_3.4.29`. Some entries use a single `@` version suffix instead of the default `@@` form, preserving compatibility aliases for older symbol versions.

The chunk covers early sorted mangled names through the beginning of `std::invalid_argument` and PowerPC floating-point compatibility namespaces. Major symbol families visible here include C++ ABI runtime type information helpers, transactional-memory thunks for exception classes, debug-mode safe iterator/container internals, GNU extension allocators and file buffers, classic and C++11 string ABIs, filesystem APIs, locale facets, codecvt UTF conversion facets, chrono time-zone APIs, iostream extraction/insertion APIs, exception classes, and PowerPC long-double / IEEE 128-bit floating-point facet symbols.

## APIs And Entry Points

- ABI baseline format entries: each visible line follows `FUNC:<mangled-symbol><version-suffix>`. There are no object-size fields in this chunk because no `OBJECT:` or `TLS:` entries appear in lines 1-3259.
- C++ ABI runtime exports under `__cxxabiv1`: destructors and virtual helper methods for `__class_type_info`, `__si_class_type_info`, `__vmi_class_type_info`, pointer/function/member type info, enum/array/fundamental type info, and catch/upcast/dynamic-cast support. These are versioned mainly under `CXXABI_1.3`.
- Transaction-safe entry points prefixed `_ZGTt`: duplicated ABI exports for transactional-memory compatible `std::exception`, `std::logic_error`, `std::runtime_error`, and derived standard exception constructors/destructors/`what()` methods. They are mostly versioned under `GLIBCXX_3.4.22` or `CXXABI_1.3.10`.
- GNU extension APIs: `__gnu_cxx::__atomic_add`, `__exchange_and_add`, pool allocator internals, `stdio_sync_filebuf` methods for `char` and `wchar_t`, and verbose terminate / freeres helpers.
- Debug-mode support APIs: `__gnu_debug::_Safe_iterator_base`, `_Safe_sequence_base`, `_Safe_local_iterator_base`, and `_Safe_unordered_container_base` attach/detach/swap/revalidate helpers, including newer const-qualified overloads at `GLIBCXX_3.4.35`.
- Parallel-mode settings: `__gnu_parallel::_Settings::get` and `set`.
- Standard library APIs: old-ABI `std::basic_string` (`Ss`, `SbIw...`), C++11 ABI `std::__cxx11::basic_string`, stringbuf/stringstream `str()` overloads, filesystem `path` and iterator APIs, locale and money/time facets, codecvt UTF conversion facets, hash specializations, chrono time-zone APIs, iostream classes and operators, and standard exception constructors/destructors.
- PowerPC-specific floating-point compatibility APIs: `std::__gnu_cxx_ldbl128::*` and `std::__gnu_cxx_ieee128::*` locale facets and stream insertion/extraction/hash hooks under `GLIBCXX_LDBL_*` and `GLIBCXX_IEEE128_*`.

## Control Flow

There is no runtime control flow in this file. The effective control flow is external:

1. A libstdc++ shared object is built for the configured target.
2. `scripts/extract_symvers` runs `readelf --symbols` on the library, filters `.dynsym` entries, removes local/undefined and toolchain housekeeping symbols, converts function/object/TLS records into this line-oriented format, sorts, and de-duplicates them.
3. The ABI testsuite parses both the extracted symbol file and this checked-in baseline. In `testsuite_abi.cc`, `symbol::init` classifies `FUNC`, `OBJECT`, or `TLS`, extracts optional object/TLS sizes, splits the raw mangled name from the `@`/`@@` symbol version, and demangles the name for diagnostics.
4. The comparison logic reports added, removed, or incompatible-version symbols relative to this baseline.

Within the visible records, ordering is lexicographic by extracted symbol text, not by C++ subsystem. That is why unrelated APIs can sit near each other when their mangled names share prefixes.

## State And Invariants

- The baseline is target-specific state for `powerpc64le-linux-gnu`; it should reflect the ABI surface expected for that target, including PowerPC long-double and IEEE 128-bit compatibility exports.
- Every line in this chunk is a function symbol. The ABI parser therefore does not consume size fields in this span.
- Symbol version suffixes are semantically part of the ABI. Changing `GLIBCXX_3.4.N`, `CXXABI_1.3.N`, `GLIBCXX_LDBL_*`, or `GLIBCXX_IEEE128_*` on an existing symbol is an ABI change, not a cosmetic edit.
- `@@` denotes the default version for a symbol name. Single-`@` entries preserve non-default compatibility versions where older clients may bind to historical implementations.
- The chunk includes both old and C++11 string ABI exports. The coexistence of `std::basic_string` old-ABI manglings such as `Ss` and `std::__cxx11::basic_string` manglings is intentional dual-ABI state.
- Several APIs appear in char and wchar variants, or old ABI and `__cxx11` variants. These pairs should be treated as independent exported ABI commitments.
- Floating-point variants are not generic duplicates. `GLIBCXX_LDBL_*` and `GLIBCXX_IEEE128_*` symbols expose PowerPC-specific long-double / IEEE 128-bit ABI compatibility paths.

## Dependencies

- ELF symbol extraction depends on GNU `readelf` or the Solaris fallback script, shell filtering, `awk`, `sort`, and `uniq`.
- ABI parsing and comparison depend on `sources/gcc/libstdc++-v3/testsuite/util/testsuite_abi.cc` and its `testsuite_abi.h` declarations.
- Build configuration wires `scripts/extract_symvers` from `scripts/extract_symvers.in` through `configure.ac`.
- Symbol-version names come from libstdc++/libsupc++ version scripts and source annotations outside this baseline file.
- Exported functions correspond to implementations across libsupc++ and libstdc++ sources: exception/runtime type-info support, debug containers, parallel mode, allocators, locale facets, filesystem, chrono, strings, streams, codecvt, and PowerPC floating-point compatibility code.
- The baseline depends on target configuration options such as hosted libstdc++, symbol versioning, dual ABI, wchar support, filesystem support, chrono/time-zone support, and PowerPC long-double compatibility settings.

## Risks And Edge Cases

- Manual edits to a baseline can hide real ABI regressions or create false test failures. This file should normally be regenerated from a known-good target build rather than hand-curated line by line.
- Sorting and locale are part of reproducibility. `extract_symvers` forces `LC_ALL=C` and `LANG=C`; using a different ordering can perturb baselines even when the ABI did not change.
- Single-`@` compatibility aliases are easy to miss during review but are important for preserving old-version bindings.
- The visible chunk contains new-looking exports such as `GLIBCXX_3.4.35` string `starts_with`/`ends_with` and debug const-overload symbols. Adjacent chunks may contain related object/vtable/typeinfo records needed to fully validate those APIs.
- The ABI meaning of mangled names is opaque without demangling. Reviewers should not infer source-level signatures solely from abbreviated manglings such as `Ss`, `Si`, `So`, or `Sd` unless demangled by tooling.
- PowerPC float compatibility symbols can look duplicative beside ordinary locale and iostream symbols. Removing or collapsing them would affect binaries built against long-double or IEEE 128-bit variants.
- This line range ends mid-family near standard exception and floating-point facet exports, so counts and family coverage are incomplete for the whole file.

## Unresolved Cross-Chunk References

- Lines after 3259 continue the same baseline and likely include the rest of `std::__gnu_cxx_ldbl128`, additional standard library functions, object symbols, TLS symbols, vtables, typeinfo, and version-node coverage.
- The version-script definitions that assign each symbol to `GLIBCXX_*`, `CXXABI_*`, `GLIBCXX_LDBL_*`, and `GLIBCXX_IEEE128_*` are outside this chunk.
- Implementations for the exported APIs are spread across libstdc++ and libsupc++ source files; this chunk only records their exported ABI names.
- The ABI testsuite comparison policy, known compatible version list, and diagnostics are external to this file in `testsuite_abi.cc`.
- The generated baseline for other targets may differ substantially; conclusions here are scoped only to `powerpc64le-linux-gnu`.
- This is only a chunk report. It does not merge adjacent reports and does not mark any checklist item complete.


### chunk_8703ea05a18e_0002 lines 3260-6736

# Chunk Research: chunk_8703ea05a18e_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/powerpc64le-linux-gnu/baseline_symbols.txt`
Line range: 3260-6736

## Scope

This chunk is the second and final slice of the `powerpc64le-linux-gnu` libstdc++ ABI baseline symbol list. The source file has 6,736 lines total, so this range runs from a mid-file symbol boundary through the physical end of the baseline.

The content is data, not executable source. Each line records an exported dynamic symbol expected from the libstdc++/libsupc++ build for this target. The ABI test machinery compares a freshly built library's exported symbols against this baseline to detect removals, version changes, object-size changes, or unexpected additions.

## APIs And Symbols Covered

- The chunk contains 3,477 baseline records: 1,836 `FUNC` records and 1,641 `OBJECT` records.
- Function records use the shape `FUNC:<symbol>@<version>` or `FUNC:<symbol>@@<default-version>`.
- Object records use the shape `OBJECT:<size>:<symbol>@<version>` for exported data/RTTI/vtables/guards, plus `OBJECT:0:<version-node>` records near the end for version definitions.
- The function half runs from line 3260 through line 5095. The object/version-node half starts at line 5096 and continues through line 6736.
- The visible API families include locale facets and caches, iostream and stringstream specializations, `condition_variable`, atomic futex helpers, codecvt UTF conversion bases, `std::chrono` clocks and time-zone database entry points, `std::pmr` memory resources, `std::__cxx11` string/stream/locale APIs, format support helpers, `to_chars`/`from_chars` floating-point conversion helpers, allocation/deallocation operators, C++ exception ABI functions, math wrappers, RTTI objects, vtables, VTTs, typeinfo names, facet ids, guard variables, and static data such as `npos` and category singletons.
- The powerpc64le long-double ABI surface is explicit: `GLIBCXX_LDBL_*`, `CXXABI_LDBL_*`, `std::__gnu_cxx_ldbl128`, and `long double` math/conversion records are present.
- IEEE 128-bit floating-point support is also explicit through `GLIBCXX_IEEE128_*`, `CXXABI_IEEE128_*`, `std::__gnu_cxx_ieee128`, and `__ieee128` conversion/facet records.
- Version coverage spans old and new libstdc++ ABI nodes, with many records at `GLIBCXX_3.4`, `GLIBCXX_3.4.21`, `GLIBCXX_3.4.26`, `GLIBCXX_3.4.29`, `GLIBCXX_3.4.31`, `GLIBCXX_3.4.34`, and `GLIBCXX_3.4.35`; C++ ABI records include `CXXABI_1.3` through newer nodes such as `CXXABI_1.3.17`, plus target-specific `CXXABI_LDBL_1.3`, `CXXABI_IEEE128_1.3.13`, and `CXXABI_TM_1`.
- The last section contains 65 `OBJECT:0:` records naming ABI version nodes. These are not ordinary exported data objects with storage size; they preserve the expected version-definition namespace in the baseline.

## Control Flow

There is no runtime control flow in this chunk. Its control role is external and data-driven:

1. The libstdc++ build/test process builds shared libraries for the target.
2. ABI-check scripts collect and normalize exported dynamic symbols, symbol versions, object sizes, and version nodes from those libraries.
3. The normalized result is compared against this baseline file.
4. A mismatch reports an ABI change for maintainers to investigate, accept by regenerating baselines, or reject by fixing the implementation/export map.

The ordering is meaningful for deterministic diffs and for generated baseline comparisons, even though no branch or call graph is encoded directly in the file.

## State And Data Effects

- This chunk mutates no program state at runtime.
- As repository state, it is part of the expected ABI contract for `powerpc64le-linux-gnu`.
- Each `FUNC` line constrains the presence and symbol-version binding of a callable export.
- Each nonzero `OBJECT` line constrains both presence/version and the recorded size of an exported object, vtable, typeinfo object, VTT, guard variable, facet id, category singleton, or static data member.
- The `@@` default-version marker versus single `@` non-default-version marker is semantically important. For example, the chunk includes compatibility aliases such as old and new versions of selected stream iterator and condition-variable symbols.
- Object sizes are target-sensitive. Sizes such as vtable byte counts, RTTI object sizes, and `long double`/IEEE128-related entries reflect the powerpc64le ABI and should not be generalized to other targets.
- Because this is the final chunk, it also closes the file's version-node inventory; missing tail records could hide entire version namespaces from ABI comparison.

## Dependencies

- Produced and consumed by GCC/libstdc++ ABI baseline tooling under `libstdc++-v3/config/abi`; exact driver scripts and makefile rules are outside this chunk.
- Depends on the GNU/ELF dynamic symbol and symbol-versioning model: mangled names, `@`/`@@` version suffixes, and version-node definitions are all ELF ABI concepts.
- Depends on the Itanium C++ ABI mangling and RTTI/vtable naming scheme (`_ZTV`, `_ZTI`, `_ZTS`, `_ZTT`, `_ZGV`, `__cxa_*`, allocation operator encodings).
- Depends on the libstdc++ version scripts and implementation sources that actually export these records. Visible symbol families point to implementation areas such as locale, iostreams, string, chrono/time-zone database, memory resources, format, charconv, atomics/threading, exception handling, and math compatibility wrappers.
- Depends on target configuration for powerpc64le GNU/Linux, especially long-double mode and IEEE 128-bit floating-point support.
- The readable C++ API names require demangling tools such as `c++filt`; the file itself stores raw linker symbol names.

## Risks And Invariants

- Manual edits are high risk. Removing or renaming a line can either mask an ABI regression or force false ABI failures.
- The distinction between `@` and `@@` must be preserved. Changing default-version binding is an ABI-affecting change even when the mangled symbol name is unchanged.
- The `OBJECT:<size>:` field is part of the contract. Regenerating on a host with different target flags, long-double mode, or layout assumptions can produce misleading diffs.
- The zero-sized `OBJECT:0:<version>` entries are sentinel version-node records, not missing-size bugs. Treating them as malformed ordinary objects would corrupt analysis.
- The file is sorted in the normalized baseline order: function exports first in this range, then object/version records. Reordering may create noisy diffs or confuse simple line-oriented checks.
- Many constructor/destructor and thunk records appear duplicated after demangling because C++ ABI variants have distinct mangled names. They should not be deduplicated by demangled spelling.
- ABI additions at recent nodes such as `GLIBCXX_3.4.35` are intentional compatibility boundaries. Moving them to older nodes, or vice versa, changes which consumers can bind to them.
- The chunk starts mid-baseline at a valid symbol line, but it does not include earlier exported symbols from the same target file. Whole-file ABI conclusions require merging with chunk 0001.

## Unresolved Cross-Chunk References

- Lines 1-3259 are outside this chunk and contain the earlier half of the same baseline. They are needed for a complete inventory of exported symbols.
- The generation path for `baseline_symbols.txt`, including the exact normalization script and target library build flags, is not visible in this data chunk.
- The version scripts that decide symbol-node placement are outside this file.
- Implementation sources for the recorded APIs are outside this chunk, so behavioral semantics of `std::chrono`, `std::pmr`, locale facets, charconv, format, and exception helpers are inferred only from symbol names.
- The ABI test driver that interprets `FUNC`, `OBJECT`, size fields, default versions, and `OBJECT:0` version-node entries is not included here.
- Cross-target comparison baselines are outside this range; target-specific differences for powerpc64le long-double and IEEE128 support require checking sibling baseline files.

