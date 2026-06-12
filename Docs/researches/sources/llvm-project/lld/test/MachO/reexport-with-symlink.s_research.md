# Research: sources/llvm-project/lld/test/MachO/reexport-with-symlink.s

## Purpose
Tests that symlinked paths do not break reexport resolution or install-name/load-command expectations. The file is a lit-style regression test for Re-exported dylib discovery through symlinks.

## Important APIs/Data Structures
symlinked dylib paths, `-reexport_library`/sub-library style links, install names, and Mach-O load command dumps. Source-local sections include None called out explicitly in this source. Source-local symbols/directives include `_main`.

## Control Flow
The test creates dylibs and symlinks, links consumers through those paths, then checks the resulting reexport/load metadata.
The RUN pipeline has 4 command lines; it starts with `rm -rf %t; split-file %s %t` and finishes with `%lld -arch arm64 -platform_version macos 11.0 11.0 -o %t/test -framework Developer -F %t/Developer/Library/Frameworks -L %t/Developer/usr/li`.

## Dependencies
Requires symlink support and uses shell filesystem operations, `%lld`, dump tools, and FileCheck.
Additional source-local dependency signals: constraints: REQUIRES: aarch64; UNSUPPORTED: system-windows; tools: `llvm-mc`, `%lld`, `FileCheck`; split-file members: `Developer/Library/Frameworks/Developer.framework/Versions/A/Developer`, `Developer/usr/lib/libDeveloperSupport.tbd`, `test.s`.

## Integration Points
Covers path canonicalization around DylibFile loading and reexport tracking.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Over-canonicalizing or under-canonicalizing paths can duplicate libraries, miss reexports, or emit unstable load commands.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
FileCheck validates the expected dylib/load-command names.
Additional signals: sample expected output: `REQUIRES: aarch64`; `UNSUPPORTED: system-windows`; `RUN: rm -rf %t; split-file %s %t`.
