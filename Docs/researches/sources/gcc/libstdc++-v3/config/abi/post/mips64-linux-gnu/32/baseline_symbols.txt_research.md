# Research: sources/gcc/libstdc++-v3/config/abi/post/mips64-linux-gnu/32/baseline_symbols.txt

## Purpose

This file is an ABI baseline manifest for the `mips64-linux-gnu` `32` configuration of `libstdc++`. It records the exported symbol surface that the built library is expected to provide for this target, including symbol kind, object size where relevant, mangled symbol name, and version tag. Its role is contractual rather than executable: it gives the ABI checking machinery a canonical snapshot that can be compared against a newly built library to detect unintended interface or versioning drift.

## Important APIs/Data Structures

The file is line-oriented and effectively defines a flat symbol table. Each entry uses one of a small number of record shapes:

- `FUNC:<mangled-name>@@<version>` for exported functions.
- `OBJECT:<size>:<mangled-name>@@<version>` for exported data objects and RTTI/vtable-related objects, with the recorded object size.
- `TLS:<size>:<mangled-name>@@<version>` for exported thread-local storage objects.

The data itself is dominated by:

- `GLIBCXX_*` versioned symbols for the standard library surface.
- `CXXABI_*` and `CXXABI_TM_1` versioned symbols for ABI/runtime support.
- Mangled names for standard library entities such as `std::string`, streams, locale facets, exceptions, RTTI, vtables, and `__gnu_*` internals.

There are no higher-level containers or sections beyond the ordered list; consumers are expected to parse each line independently.

## Control Flow

There is no runtime control flow in this file, but there is an implied validation flow in the build and ABI check pipeline:

1. A target-specific `libstdc++` build for `mips64-linux-gnu` in the `32` ABI mode produces a shared library export set.
2. Tooling extracts exported symbols, symbol versions, and object sizes from that build artifact.
3. The extracted set is compared against this baseline file.
4. Any added, removed, resized, or re-versioned symbol is treated as an ABI signal that may require investigation or an intentional baseline update.

The ordering appears stable and deterministic enough to support diff-based review, but the semantic unit is each individual symbol entry rather than the file position.

## Dependencies

This file depends on external build artifacts and ABI extraction tools rather than source-level APIs:

- A successfully built `libstdc++.so` for the exact `mips64-linux-gnu/32` target.
- Symbol inspection tooling capable of reading ELF exports, symbol versions, TLS entries, and object sizes.
- The GCC/libstdc++ version-script and ABI management process that assigns `GLIBCXX_*` and `CXXABI_*` tags.

At the content level, the manifest reflects dependencies on:

- Standard library implementation symbols from `libstdc++`.
- C++ ABI runtime entities from `libsupc++`/ABI support code.
- Platform-specific ABI conventions for MIPS64 running the 32-bit ABI variant.

## Integration Points

The path places the file under `config/abi/post/.../baseline_symbols.txt`, which indicates it participates in the post-build ABI baseline system for a specific target tuple and ABI mode. It integrates with:

- Target-specific ABI regression checks for `libstdc++`.
- Release engineering workflows that need to preserve backwards-compatible exported symbols.
- Reviews of library changes that may alter symbol visibility, version tags, object layouts, or target-conditioned feature availability.

Because it is architecture- and ABI-specific, it is not interchangeable with baselines from other directories. A symbol difference may be valid on another target while still being a regression here.

## Risks

- Stale baseline risk: if the implementation changes intentionally but this file is not updated in step, ABI checks will fail or produce noisy diffs.
- False confidence risk: matching this file does not prove behavioral compatibility; it only proves the exported ABI surface still matches the recorded baseline.
- Target skew risk: using the wrong architecture, endianness, libc environment, or ABI width when generating comparison data can produce misleading failures.
- Object-size sensitivity: `OBJECT` and `TLS` records encode sizes, so layout-affecting changes can register as ABI breaks even when names remain constant.
- Version-tag drift: changes from one `GLIBCXX_*` or `CXXABI_*` tag to another can break consumers that rely on exact symbol version resolution.
- Internal-symbol exposure risk: entries under `__gnu_*` and ABI support namespaces show that non-user-facing internals are still part of the shipped ABI contract once exported.

## Test/Build Signals

Observable signals from the file itself:

- The manifest contains 3697 lines.
- Record distribution is heavily function-oriented: 2535 `FUNC`, 1160 `OBJECT`, and 2 `TLS` entries.
- Symbol versions are concentrated in `GLIBCXX_3.4`, with additional later `GLIBCXX_3.4.x` revisions and multiple `CXXABI_1.3.x` tags, indicating accumulated compatibility layers rather than a single uniform version boundary.
- The presence of vtables (`_ZTV*`), typeinfo (`_ZTI*`, `_ZTS*`), locale facets, iostreams, threading support, debug iterators, and exception/runtime symbols suggests this baseline spans most of the public and semi-public shared-library ABI surface.

Practical build/test interpretation:

- A clean ABI check should reproduce this symbol inventory exactly for the `mips64-linux-gnu/32` configuration.
- Deviations in symbol count, version suffixes, or object sizes are strong regression signals even if compilation and unit tests still pass.
- Since this is a post-build artifact, the most relevant validation signal is successful ABI comparison rather than source-level unit execution.
