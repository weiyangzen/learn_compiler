# Research: sources/gcc/libstdc++-v3/config/abi/post/mips-linux-gnu/baseline_symbols.txt

## Purpose

This file is a platform-specific ABI baseline manifest for libstdc++ on `mips-linux-gnu`. It records the exported symbol surface that the post-build ABI comparison machinery expects to see for this target, covering both `GLIBCXX_*` and `CXXABI_*` versioned exports. Its practical role is to act as a frozen compatibility contract: when the library is rebuilt, tooling can compare the generated symbol table against this baseline and flag accidental ABI additions, removals, or version changes.

Unlike implementation source files, this manifest does not define behavior directly. It defines the observable binary interface that downstream binaries depend on, including standard library entry points, RTTI/typeinfo objects, vtables, locale facets, stream classes, allocator internals, and C++ ABI support types.

## Important APIs/Data Structures

The file is a line-oriented dataset with two record forms:

- `FUNC:<mangled-name>@@<symbol-version>`
- `OBJECT:<size>:<mangled-name>@@<symbol-version>`

Important data encoded in each record:

- Symbol kind: `FUNC` or `OBJECT`.
- Object size for data symbols: examples near the end of the file include `OBJECT:4:...`, `OBJECT:8:...`, `OBJECT:64:...`.
- Mangled ELF symbol name: for example `__cxxabiv1` RTTI helpers, `std::basic_string` methods, iostream types, locale facets, and `__gnu_cxx` internals.
- Symbol version tag: examples include `GLIBCXX_3.4`, `GLIBCXX_3.4.10`, `CXXABI_1.3`, and `CXXABI_1.3.2`.

The manifest is effectively a serialized ABI index. There are no higher-level sections, but the contents naturally cluster into:

- C++ ABI runtime symbols such as `__class_type_info`, `__si_class_type_info`, and related RTTI/dynamic-cast helpers.
- Standard library implementation symbols such as `std::string`, streams, locale, numeric limits, and file buffers.
- GNU extension/debug/parallel symbols such as `__gnu_debug`, `__gnu_parallel`, and `__gnu_cxx`.
- Data exports including typeinfo objects (`_ZTI*`), type names (`_ZTS*`), construction vtables (`_ZTT*`), and virtual tables (`_ZTV*`).

The current file contains 3290 total entries:

- 2297 `FUNC` entries.
- 993 `OBJECT` entries.

## Control Flow

The file has no runtime control flow, but it participates in build-time control flow:

1. A libstdc++ build for `mips-linux-gnu` produces shared-library export tables.
2. ABI checking tooling derives the actual exported symbol list from the built artifacts.
3. That generated list is compared against this baseline manifest.
4. Differences indicate an ABI contract change, which may be intentional and require baseline regeneration, or accidental and require code/toolchain fixes.

Within that comparison flow, each line is processed as an atomic expected symbol record. `FUNC` records assert symbol existence plus versioning. `OBJECT` records additionally assert data-object size, making the file sensitive not only to symbol presence but also to layout-affecting changes.

## Dependencies

This file depends on surrounding ABI tooling conventions rather than language-level imports:

- The libstdc++ ABI checking pipeline must understand the `FUNC` and `OBJECT:<size>` formats.
- The build must produce ELF versioned symbols so tags like `@@GLIBCXX_3.4` and `@@CXXABI_1.3` can be compared directly.
- Mangled-name stability depends on the compiler ABI, template instantiation set, target ABI, and enabled library components for `mips-linux-gnu`.

The contents also reflect indirect dependencies on:

- libsupc++ / C++ ABI runtime exports.
- libstdc++ component configuration for strings, streams, locales, exceptions, and debug helpers.
- Target-specific ABI details that can affect data sizes, vtable emission, or symbol availability.

## Integration Points

This baseline integrates with the libstdc++ configuration tree under `config/abi/post/<target>/`, which implies it is part of the post-build ABI verification path for a specific target triple. It serves as an authoritative expected output for:

- ABI regression checks in GCC/libstdc++ maintenance workflows.
- Release engineering when confirming that a platform’s exported ABI remains compatible.
- Toolchain update review, where a diff against this file reveals externally visible impact.

It also integrates implicitly with linker version scripts and symbol version maps, because many lines validate not just existence of an export but its attachment to a specific `GLIBCXX_*` or `CXXABI_*` namespace version.

## Risks

- Accidental ABI drift: removing or renaming symbols in the library without updating intended compatibility policy will cause baseline mismatches.
- Silent layout drift: `OBJECT` records encode sizes, so target ABI changes can break compatibility even when names remain identical.
- Overexposure of internal symbols: entries under `__gnu_cxx`, `__gnu_debug`, or allocator internals show that non-user-facing implementation details have become part of the exported ABI surface and are expensive to change later.
- Target skew: this baseline is specific to `mips-linux-gnu`; reusing it for another target or multilib variant would produce false positives and false negatives.
- Version tag regressions: moving an existing symbol to a different `GLIBCXX_*` or `CXXABI_*` version node is an ABI break even if the symbol body remains functionally equivalent.
- Tooling fragility: parsers must handle both function and sized-object record forms correctly; any mismatch in parser expectations can misreport ABI status.

## Test/Build Signals

Signals visible from the file itself:

- The manifest is nontrivial and comprehensive, with thousands of entries, which indicates it is meant for automated comparison rather than hand inspection.
- Presence of versioned exports such as `GLIBCXX_3.4`, `GLIBCXX_3.4.10`, `CXXABI_1.3`, and `CXXABI_1.3.2` shows the build is expected to preserve symbol versioning across releases.
- Mixed `FUNC` and `OBJECT` entries indicate the ABI check covers both callable interfaces and exported data layout.
- The tail of the file contains many RTTI, vtable, and facet objects, which are common sources of ABI sensitivity in C++ library builds.

Practical build/test interpretation:

- A passing ABI check means the built `mips-linux-gnu` libstdc++ export surface matches this manifest exactly enough for the comparison tooling’s rules.
- A failing ABI check should be investigated as either an intentional exported-interface change that needs baseline refresh, or a regression caused by compiler flags, configuration toggles, target ABI changes, or library code changes.
