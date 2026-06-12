# Research: sources/gcc/libstdc++-v3/config/abi/post/mips64-linux-gnu/baseline_symbols.txt

## Purpose

This file is a platform-specific ABI baseline manifest for `libstdc++` on `mips64-linux-gnu`. It records the set of exported symbols and their version tags that the built library is expected to expose after ABI processing. The file is not implementation code; it is a compatibility contract used to detect ABI drift across toolchain changes, configuration changes, or accidental symbol export regressions.

## Important APIs/Data Structures

- Flat line-oriented record format. Each line is one exported symbol entry.
- `FUNC:<mangled-name>@@<version>` entries describe exported functions, such as RTTI helpers and library methods visible from the shared object.
- `OBJECT:<size>:<mangled-name>@@<version>` entries describe exported data objects together with an expected object size.
- Mangled symbol names encode C++ entities from several domains visible in the baseline:
  - C++ ABI runtime types under `__cxxabiv1`, including RTTI and exception-support symbols.
  - `libstdc++` standard-library entities such as strings, iostreams, locales, facets, futures, and exceptions.
  - GNU extension/debug/parallel components such as `__gnu_debug`, `__gnu_cxx`, and `__gnu_parallel`.
- Version tags such as `GLIBCXX_3.4`, `GLIBCXX_3.4.15`, and `CXXABI_1.3.5` act as the compatibility namespace for each exported symbol.

Observed file-level signals from this baseline:

- Total entries: 3747.
- Function entries: 2535.
- Object entries: 1212.
- The dominant version namespace is `GLIBCXX_3.4`, with later incremental `GLIBCXX_3.4.x` and `CXXABI_1.3.x` additions layered on top.

## Control Flow

There is no runtime control flow in the file itself. Its effective control flow is validation-oriented:

1. A `libstdc++` build for `mips64-linux-gnu` emits exported symbols from the produced shared library.
2. ABI comparison tooling normalizes those exports into the same textual shape used here.
3. The generated symbol list is compared against this baseline.
4. Differences indicate either an intended ABI evolution requiring baseline updates or an unintended ABI regression that should block or investigate the build.

Within the file, ordering is data-driven rather than behavioral. The file starts with function exports, including core ABI runtime symbols, and ends with object exports such as typeinfo, vtables, guard variables, and facet identifiers.

## Dependencies

- Depends on the `mips64-linux-gnu` target ABI and the exact symbol export shape of the corresponding `libstdc++` shared library.
- Depends on C++ name mangling and ELF symbol versioning conventions to remain stable enough for textual comparison.
- Depends on external ABI-generation or diff tooling in the `libstdc++` build/release process; this file only stores the expected result.
- Indirectly depends on subsystems whose symbols appear here:
  - `libsupc++` / C++ ABI runtime (`CXXABI_*` symbols).
  - Standard library shared object exports (`GLIBCXX_*` symbols).
  - Locale, I/O, threading, exception, and debug-support implementations that contribute exported symbols.

## Integration Points

- Integrated into GCC `libstdc++-v3` ABI tracking under `config/abi/post/<target>/`, which indicates this is a post-processed baseline specific to one target triplet.
- Serves as an input artifact for release engineering and regression checks when maintainers validate whether a build preserves the expected external ABI.
- Connects platform-specific builds to the global libstdc++ symbol-versioning scheme by pinning the exact exported surface for this target.
- Provides a reference point when backports or toolchain upgrades change symbol exposure, object sizes, or version assignments.

Concrete examples in this file show the breadth of those integration points:

- Early lines capture low-level ABI/runtime and debug helpers, for example `__cxxabiv1` destructors and `__gnu_debug` iterator machinery.
- Mid-file entries include standard library locale and money/time facet support.
- Trailing object entries include RTTI/typeinfo objects, vtables, and guard variables whose presence and size matter to ABI consumers.

## Risks

- High churn sensitivity: adding, removing, renaming, or re-versioning exported symbols will produce diffs even when the change is intentional.
- False confidence risk: a matching symbol list does not guarantee semantic compatibility; it only confirms exported symbol presence, size metadata for objects, and version labels.
- Target-specific drift risk: because this baseline is under `mips64-linux-gnu`, copying assumptions from another target can hide architecture- or ABI-specific differences.
- Size-field fragility for `OBJECT` entries: object layout or ABI packing changes can break compatibility even if names remain unchanged.
- Mangled-name opacity: manual review is error-prone because semantic meaning is encoded in mangled C++ identifiers rather than human-readable declarations.
- Symbol version mistakes are particularly dangerous because a symbol can still exist while being attached to the wrong `GLIBCXX_*` or `CXXABI_*` version node.

## Test/Build Signals

- Strong build signal: this file exists specifically to support ABI validation for `libstdc++` builds targeting `mips64-linux-gnu`.
- Expected validation pattern: compare the built library's exported symbol table against this file and treat unexpected additions/removals/version changes as review triggers.
- Useful quick checks visible from the artifact itself:
  - Entry counts should remain explainable; sudden large shifts suggest export-surface changes.
  - `FUNC` versus `OBJECT` balance can reveal category-specific regressions.
  - Version namespace distribution can expose accidental back-versioning or incorrect new symbol tagging.
  - Object-size prefixes on `OBJECT` lines provide a coarse signal for data-layout changes.
- From the inspected file contents:
  - The baseline begins with `FUNC` entries for C++ ABI RTTI/type-info support.
  - The file contains both default-version exports (`@@...`) and a small number of non-default version references (`@...`), which comparison tooling must handle correctly.
  - The file ends with `OBJECT` entries for RTTI and construction-related support objects, reinforcing that data exports are part of the tracked ABI surface.
