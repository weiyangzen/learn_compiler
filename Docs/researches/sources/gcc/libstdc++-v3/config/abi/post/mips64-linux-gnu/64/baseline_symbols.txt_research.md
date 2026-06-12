# Research: sources/gcc/libstdc++-v3/config/abi/post/mips64-linux-gnu/64/baseline_symbols.txt

## Purpose

This file is a post-build ABI baseline manifest for the 64-bit `mips64-linux-gnu` libstdc++ target. It records the exported symbol surface that the target runtime is expected to expose, including the symbol kind and version tag. Its role is contractual rather than executable: it gives ABI verification tooling a stable reference for detecting accidental additions, removals, renames, or version regressions in `libstdc++`/`libsupc++` artifacts for this platform.

## Important APIs/Data Structures

The file is a flat line-oriented dataset with one exported symbol per line. The effective record structure is:

```text
<KIND>:<MANGLED_OR_DATA_SYMBOL>@@<VERSION>
```

Observed symbol kinds in this baseline are:

- `FUNC`: function exports. This is the dominant category and includes libstdc++, C++ ABI, locale, iostream, string, debug, and parallel-mode entry points.
- `OBJECT`: data exports such as vtables, RTTI objects, facet tables, and global state symbols.
- `TLS`: thread-local storage exports, which are rare and therefore especially sensitive ABI markers.

The symbol payloads are already linker-facing identifiers rather than source-level APIs. They include:

- Itanium C++ ABI mangled names such as `__cxxabiv1` RTTI and exception support entry points.
- Versioned `GLIBCXX_*` and `CXXABI_*` symbol namespaces, which encode ABI evolution history.
- Legacy and compatibility exports, including multiple version tags for related interfaces where the runtime preserves backward compatibility.

## Control Flow

There is no runtime control flow in the file itself. The operational flow is external and data-driven:

1. A libstdc++ build for `mips64-linux-gnu/64` produces shared objects with exported symbols.
2. ABI checking scripts or release validation tooling enumerate those exports from the built libraries.
3. The observed export list is normalized into the same textual shape used here.
4. The normalized result is compared against `baseline_symbols.txt`.
5. Any mismatch signals an ABI contract change that must be explained, intentionally baselined, or treated as a regression.

Within the manifest, ordering appears to be deterministic and grouped by exported symbol spelling rather than by subsystem. That stable ordering matters because review and diff tooling typically operate line-by-line.

## Dependencies

This file depends on surrounding ABI-check infrastructure, but only as input data. From the file contents alone, the concrete external dependencies are:

- The GNU linker/ELF symbol model, because entries are expressed as exported ELF symbols with version suffixes.
- `libstdc++` and `libsupc++` build outputs for the `mips64-linux-gnu` 64-bit target.
- The libstdc++ symbol versioning scheme, especially `GLIBCXX_*` and `CXXABI_*`.
- C++ ABI conventions for mangled names and RTTI/vtable symbol emission.

The file has no include relationship, code-level imports, or callable APIs of its own.

## Integration Points

This baseline integrates with the target-specific ABI validation path under `libstdc++-v3/config/abi/post/...`. The path layout itself encodes the integration boundary:

- `config/abi/post/`: indicates this artifact is consumed after build/link stages, during ABI post-processing or comparison.
- `mips64-linux-gnu/64/`: scopes the baseline to one architecture/ABI tuple, preventing cross-target symbol drift from being conflated.
- `baseline_symbols.txt`: acts as the canonical expected export inventory for that tuple.

In practical terms, maintainers updating exported interfaces for this target would need corresponding baseline updates here after confirming the ABI change is intentional. Release and regression workflows can also diff this file across toolchain revisions to audit platform-specific ABI movement.

## Risks

- Manual edits are high risk because every line is an ABI assertion; a typo in symbol spelling, kind, or version tag can hide a real regression or create a false failure.
- Symbol version drift is subtle. Changing `GLIBCXX_*`/`CXXABI_*` tags without changing the base name still represents a compatibility change.
- Target skew is possible if a baseline from another architecture or ABI width is copied here, because many symbols overlap while a smaller subset differs in ways that matter.
- Ordering instability can create noisy diffs and make ABI review harder even when the symbol set is unchanged.
- `TLS` entries are sparse, so accidental loss or reclassification of thread-local exports may be easy to miss without strict checking.
- The file mixes modern and legacy compatibility exports; removing old-version aliases can break downstream binaries even if newer symbols remain present.

## Test/Build Signals

The file itself does not build, but it exposes several strong validation signals:

- Line count is a coarse completeness signal. The current file contains 3,749 entries.
- Record-type distribution is a useful sanity check: 2,535 `FUNC`, 1,212 `OBJECT`, and 2 `TLS` entries were observed.
- Presence of both `GLIBCXX_*` and `CXXABI_*` versions indicates the baseline spans standard library and low-level ABI support layers.
- Repeated families of symbols for strings, streams, locales, RTTI, debug iterators, and allocator internals suggest the manifest is capturing the expected breadth of the exported runtime surface.
- Build or CI failures around ABI comparison would likely show up as line diffs against this file rather than compile errors.

When validating changes, the key signal is whether diffs in this manifest correspond to deliberate ABI policy decisions for `mips64-linux-gnu/64`; unexplained diffs should be treated as release-blocking until resolved.
