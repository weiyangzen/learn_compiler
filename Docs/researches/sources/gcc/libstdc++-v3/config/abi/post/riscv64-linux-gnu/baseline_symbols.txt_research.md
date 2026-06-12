# Research: sources/gcc/libstdc++-v3/config/abi/post/riscv64-linux-gnu/baseline_symbols.txt

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_14cfcc8be6c1_0001: lines 1-3513
- chunk_fe044c3facbd_0002: lines 3514-6150

## Synthesized Findings

### chunk_14cfcc8be6c1_0001 lines 1-3513

# Chunk Research: chunk_14cfcc8be6c1_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/riscv64-linux-gnu/baseline_symbols.txt`  
Line range: 1-3513

## Scope

This chunk is the first 3,513 lines of the RISC-V 64-bit GNU/Linux libstdc++ ABI baseline symbol list. It is not C++ implementation code; it is test/reference data consumed by libstdc++ ABI checking machinery to verify that a built shared library exports the expected versioned symbols for this target.

Every visible line is a function export record with the shape `FUNC:<mangled-symbol>@@<symbol-version>`. The chunk begins with C++ module initializer and transactional-memory clone entries, then covers CXXABI runtime type-info helpers, `__gnu_*` support internals, old-ABI `std::basic_string`, filesystem, locales, iostream/stringstream facets, exception and thread-related APIs, and a large part of new-ABI `std::__cxx11::basic_string<char>` plus the beginning of `std::__cxx11::basic_string<wchar_t>`.

## APIs And Data Defined

- The chunk contributes 3,513 exported function-symbol expectations to the RISC-V libstdc++ baseline.
- No standalone API, function body, variable definition, or executable statement is defined here. The public surface is the text data itself.
- All entries in this range are `FUNC` entries. No `OBJECT`, `TLS`, `NOTYPE`, size, or weak-marker records are visible in the chunk.
- Symbol versions present in this range include `CXXABI_1.3` through `CXXABI_1.3.17` and `GLIBCXX_3.4` through `GLIBCXX_3.4.35`.
- The dominant versions in this chunk are `GLIBCXX_3.4` with 1,584 entries and `GLIBCXX_3.4.21` with 919 entries. Recent visible additions include `GLIBCXX_3.4.35` entries for C++ modules, debug safe-iterator const overloads, `std::basic_string::ends_with`, and constrained/default-constructor related string symbols.
- Lines 1-2 record module initializer symbols for `std` and `std.compat`.
- Lines 3-71 record transactional-memory clone symbols for standard exception constructors, destructors, and `what()` methods.
- Lines 72-101 record CXXABI type-info class destructors for enum, array, class, pointer, function, single-inheritance, virtual-multiple-inheritance, fundamental, and pointer-to-member RTTI types.
- Lines 102-180 include `__gnu_norm`, `__gnu_debug`, `__gnu_parallel`, and `__gnu_cxx` list, debug-iterator, pool allocator, stdio filebuf, terminate-handler, and allocation-helper symbols.
- The middle of the chunk records const member functions for old-ABI `std::basic_string`, filesystem path and iterator APIs, locale facets, stringstream/stringbuf, codecvt facets, num/money/time facets, and many exception/system/thread/library helper functions.
- Lines near 3400-3513 are new-ABI `std::__cxx11::basic_string` entries, ending inside the `wchar_t` replacement overload family.

## Control Flow

There is no runtime control flow in this file. ABI test control flow treats this chunk as ordered baseline data:

- libstdc++ ABI tooling obtains the dynamic symbol table from a target library build.
- The symbol data is normalized into records comparable to this file's `FUNC:<symbol>@@<version>` form.
- The normalized build output is diffed against this target-specific baseline.
- A missing, renamed, newly exposed, or differently versioned symbol is reported as an ABI change.

Within the data ordering, the chunk is grouped mostly by mangled name sort order rather than by source file or library component. This means related C++ APIs can appear in separate regions when old-ABI and `std::__cxx11` manglings differ.

## State And Data Effects

- This file has no runtime state and performs no mutation.
- The data affects test state indirectly: each line is an expected exported symbol for the `riscv64-linux-gnu` libstdc++ shared library ABI.
- Symbol versions encode compatibility contracts. For example, old string and locale APIs often remain under `GLIBCXX_3.4`, new-ABI `std::__cxx11` string APIs mostly use `GLIBCXX_3.4.21`, filesystem APIs use `GLIBCXX_3.4.26`, stringstream `view()`/allocator accessors use `GLIBCXX_3.4.29`, selected time parsing helpers use `GLIBCXX_3.4.30`, string allocation/replace helpers use `GLIBCXX_3.4.31` to `GLIBCXX_3.4.34`, and module/string additions appear under `GLIBCXX_3.4.35`.
- The RISC-V LP64 ABI is visible in manglings that use `m` for `unsigned long`/`size_t` and `l` for `long` in signatures such as string sizes and filebuf seek/count operations. That differs from 32-bit target baselines.
- The chunk records both public standard-library APIs and implementation-detail symbols under `__gnu_cxx`, `__gnu_debug`, `__cxxabiv1`, and private-looking `std` members. ABI checking treats them as exported compatibility surface if present in the baseline.

## Dependencies

- The baseline belongs to `libstdc++-v3/config/abi/post/riscv64-linux-gnu`, so it depends on the configured libstdc++ target tuple and target ABI.
- The data depends on libstdc++ symbol-version scripts and ABI maps that assign `GLIBCXX_*` and `CXXABI_*` versions.
- The mangled names depend on the Itanium C++ ABI name-mangling scheme used by GCC targets including RISC-V GNU/Linux.
- ABI verification depends on binutils or equivalent symbol-reading tools such as `readelf`, `nm`, or `objdump`, plus libstdc++ test scripts that canonicalize and compare exported symbols.
- Demangling for human inspection depends on tools such as `c++filt`; the checked-in data remains mangled to avoid ambiguity and match dynamic symbol tables.

## Risks And Invariants

- This is an architecture-specific ABI contract. Removing, renaming, or changing the version suffix of any line can mask a real ABI regression or create a false test failure.
- The file is generated or mechanically maintained from exported library symbols; manual edits are risky unless paired with the intended ABI update process and target validation.
- Symbol ordering matters for stable diffs and generated comparison output. Sorting with the wrong locale, demangling and remangling, or regrouping by component would create noisy or incorrect baselines.
- Version suffixes are as important as symbol names. A symbol moved from `GLIBCXX_3.4.21` to a later version, or from `CXXABI_*` to `GLIBCXX_*`, would change the dynamic linker's compatibility behavior.
- RISC-V ABI details are embedded in the mangled signatures. Copying entries from another architecture can silently introduce wrong parameter-width encodings.
- The chunk contains both old and new string ABI symbols. Treating `std::basic_string` and `std::__cxx11::basic_string` entries as duplicates would be incorrect; they represent different ABI surfaces.
- Lines 3400-3513 stop in the middle of the `std::__cxx11::basic_string<wchar_t>` overload sequence, so this chunk alone cannot establish full coverage for that class.

## Unresolved Cross-Chunk References

- Lines 3514 onward continue the `std::__cxx11::basic_string<wchar_t>` replacement, constructor, assignment, and related overload set.
- Later chunks are needed to cover non-function records if present, vtables, typeinfo objects, iostream globals, exception objects, locale statics, allocator globals, and any remaining `GLIBCXX_*` or `CXXABI_*` symbol families.
- The generation path for this baseline is outside the chunk; the relevant ABI scripts and version maps must be inspected separately to identify how these symbols were produced.
- Source implementations for the listed APIs are outside this file, spread across libstdc++ and libsupc++ headers/sources.
- Test harness behavior that consumes this baseline is outside the chunk, so exact diff formatting, suppression rules, and update workflow must be resolved from adjacent libstdc++ ABI test infrastructure.


### chunk_fe044c3facbd_0002 lines 3514-6150

# Chunk Research: chunk_fe044c3facbd_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/riscv64-linux-gnu/baseline_symbols.txt`
Line range: 3514-6150

## Scope

This chunk is the final 2,637 lines of the RISC-V 64-bit GNU/Linux libstdc++ ABI baseline. It is declarative symbol data rather than executable source code. Each record advertises an exported ABI symbol as either `FUNC:<mangled-name>@@<version>` or `OBJECT:<size>:<mangled-name-or-version>@@<version>`.

The range contains 1,129 function records followed by 1,508 object records. Line 3514 begins in the middle of the C++11 ABI `std::__cxx11::basic_string<wchar_t>` export group, and line 6150 is the end of the file. The function/object split occurs at line 4643.

## APIs And ABI Surface

The function half, lines 3514-4642, records exported callable ABI entries. Major API families visible in this chunk include:

- `std::__cxx11::basic_string<wchar_t>` mutation, construction, assignment, indexing, append, reserve, and replacement exports, including newer ABI tags such as `GLIBCXX_3.4.29` for `reserve()` and `GLIBCXX_3.4.35` default-construction constraint variants.
- C++11 ABI locale facets under `std::__cxx11`, including `collate`, `messages`, `numpunct`, `moneypunct`, `time_get`, `money_get`, and `money_put`, with both `char` and `wchar_t` instantiations and by-name facet constructors/destructors.
- C++11 ABI string stream types: `basic_stringbuf`, `basic_istringstream`, `basic_ostringstream`, and `basic_stringstream` for `char` and `wchar_t`, including move constructors, allocator-aware constructors, `str`, `swap`, seek, overflow, underflow, and internal buffer pointer transfer helpers.
- Legacy pre-C++11 ABI stream/string/facet exports, including `std::basic_string`, classic locale facets, `std::strstream`, and stream insertion/extraction helpers, alongside equivalent `std::__cxx11` overloads.
- Runtime/library support helpers: `std::ios_base`, `std::basic_ios`, exception throw helpers, `std::terminate`, `set/get_terminate`, `set/get_unexpected`, `std::current_exception`, `std::rethrow_exception`, `std::future_category`, `std::system_category`, `std::generic_category`, `std::iostream_category`, and `std::notify_all_at_thread_exit`.
- Container/algorithm support symbols such as `std::_Rb_tree_*`, `std::__detail::_List_node_base`, `std::__cxx1998::_List_node_base`, stream buffer copy helpers, grouping verification, `std::_Hash_bytes`, and `std::_Fnv_hash_bytes`.
- Numeric conversion exports: `std::from_chars`/`std::to_chars` for floating types, plus `_Float16` and `bfloat16_t` conversion helpers under `GLIBCXX_3.4.31`.
- Newer library internals under `GLIBCXX_3.4.34` and `GLIBCXX_3.4.35`, including `std::__format` locale conversion/vformat helpers, atomic wait/notify internals, and sync buffer mutex access.
- C and C++ ABI runtime symbols such as `operator new`, `operator delete`, sized and aligned allocation/deallocation overloads, `__cxa_*` exception/thread hooks, and exported atomic flag functions.

The object half, lines 4643-6150, records exported data objects and ABI metadata. Major groups include:

- Zero-sized version marker objects for every visible `CXXABI_*`, `CXXABI_TM_1`, and `GLIBCXX_*` version node through `GLIBCXX_3.4.35`.
- Vtables, typeinfo objects, typeinfo names, and VTT objects for libstdc++, CXXABI runtime classes, stream classes, locale facets, exceptions, codecvt classes, filesystem errors, futures, threads, and PMR resources.
- Standard stream objects such as `std::cin`, `std::cout`, `std::cerr`, `std::clog`, and wide-stream counterparts.
- Locale category constants, `ios_base` format/openmode/state constants, ctype masks, facet IDs, facet guard variables, and locale/facet static state.
- `std::numeric_limits` exported constants for fundamental, character, extended integer, and character-encoding types, including `char8_t`, `char16_t`, `char32_t`, `__int128`, and `unsigned __int128`.
- Fundamental and pointer RTTI for built-in types, GNU decimal types, `_Float*` types, `std::bfloat16_t`, `char8_t`, `decltype(nullptr)`, const pointer variants, and CXXABI internal type-info classes.

## Control Flow

There is no executable control flow in this file. The only ordering is the generated ABI-baseline ordering:

- Function records run from line 3514 through line 4642.
- Object records begin at line 4643 and continue through line 6150.
- Within the function section, related overload sets are grouped by mangled symbol ordering and version tag.
- Within the object section, records are grouped primarily by exported object size and then by mangled symbol ordering.

Consumers treat this as expected-output data for ABI comparison, not as code to execute. The effective control flow is in external ABI-checking scripts that parse these records and compare them with symbols produced by a target libstdc++ build.

## State

The chunk encodes expected exported ABI state for the `riscv64-linux-gnu` libstdc++ build:

- Symbol kind: `FUNC` or `OBJECT`.
- Object byte size for `OBJECT` records. These sizes are ABI-significant and reflect the RISC-V 64-bit data model and libstdc++ layout choices.
- Mangled symbol identity, including namespace, template instantiation, ABI tags such as `B5cxx11`, constructors/destructors, thunks, RTTI, VTT, and vtables.
- Symbol version node, dominated by `GLIBCXX_3.4` and `GLIBCXX_3.4.21`, with newer exported additions through `GLIBCXX_3.4.35` and CXXABI additions through `CXXABI_1.3.17`.

Observed version distribution in this chunk is concentrated in older baseline versions, especially `GLIBCXX_3.4` and `GLIBCXX_3.4.21`, but it also includes modern additions for C++20/23 library support: `GLIBCXX_3.4.29` string stream and character conversion entries, `GLIBCXX_3.4.31` facet lookup and half/bfloat conversions, `GLIBCXX_3.4.34` format locale conversion, and `GLIBCXX_3.4.35` format/atomic wait/syncbuf/string-construction entries.

## Dependencies

The file depends on the ABI extraction and comparison machinery used by libstdc++ tests. The visible records imply dependencies on:

- The Itanium C++ ABI mangling, RTTI, vtable, VTT, constructor/destructor, and thunk naming model.
- GNU symbol versioning for `GLIBCXX_*`, `CXXABI_*`, and `CXXABI_TM_1`.
- RISC-V 64-bit GNU/Linux ABI layout, especially exported object sizes for vtables, RTTI, standard streams, and facet/static objects.
- libstdc++ implementation headers and sources for strings, streams, locales, filesystem, futures, PMR, format, atomics, exceptions, and CXXABI runtime support.
- External tools such as `nm`, `readelf`, `objdump`, `c++filt`, or libstdc++'s own ABI scripts that generate and validate this baseline.

## Risks

- Any symbol rename, removed export, changed version node, changed object size, or changed thunk/vtable/typeinfo emission can become an ABI regression for `riscv64-linux-gnu`.
- The chunk straddles old and new libstdc++ ABIs. `std::basic_string` and `std::__cxx11::basic_string` exports coexist; accidental removal of either family can break binaries built with different `_GLIBCXX_USE_CXX11_ABI` settings.
- Object sizes are architecture-sensitive. Changes that are harmless on another target may fail this baseline on RISC-V 64-bit if vtable, RTTI, standard stream, or facet object layout changes.
- Newer entries under `GLIBCXX_3.4.34` and `GLIBCXX_3.4.35` are especially sensitive because they document recently added exports for format, atomic wait, syncbuf, and constrained string construction.
- The object section includes many one-byte and four-byte constants for `numeric_limits`, ctype masks, locale categories, and iostream flags. These are easy to overlook because they are data symbols, but changing their export status or size is still ABI-visible.
- This chunk ends at EOF, so downstream merge logic must not expect a following chunk to complete any symbol group after line 6150.

## Unresolved Cross-Chunk References

- The chunk starts in the middle of the `std::__cxx11::basic_string<wchar_t>` group. Earlier overloads and related `std::__cxx11::basic_string<char>` exports are outside this range and need the previous chunk for a full string ABI inventory.
- The generated provenance of the baseline is outside this chunk. The scripts and build configuration that produce these records must be researched elsewhere in `libstdc++-v3` to explain how symbol extraction, sorting, and version filtering are performed.
- Function implementation bodies are not present here. Behavioral details for listed APIs live in libstdc++ source/header files such as string, stream, locale, format, atomic, filesystem, future/thread, and CXXABI implementation units.
- The object records include RTTI/vtable/VTT symbols whose class definitions and inheritance relationships are not visible in this file. Those require cross-reference with the corresponding libstdc++ classes.
- The chunk includes CXXABI runtime symbols and fundamental typeinfo objects, but the ABI runtime implementation and target-specific emission rules are outside this baseline file.

