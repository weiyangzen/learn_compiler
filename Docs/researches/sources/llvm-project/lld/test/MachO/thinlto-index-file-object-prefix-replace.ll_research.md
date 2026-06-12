# Research: sources/llvm-project/lld/test/MachO/thinlto-index-file-object-prefix-replace.ll

## Purpose
Validates `--thinlto-prefix-replace` and linked-objects index output when object files live under an old prefix. The file is a lit-style regression test for ThinLTO index output path prefix replacement.

## Important APIs/Data Structures
`--thinlto-index-only=<file>`, `--thinlto-prefix-replace`, `.thinlto.bc` output paths, linked objects text file, and module summaries. Source-local sections include None called out explicitly in this source. Source-local symbols/directives include None called out explicitly in this source.

## Control Flow
The test creates bitcode under `%t/old`, runs index-only without replacement, then with old-to-new prefix replacement, and checks output file locations plus recorded linked object paths.
The RUN pipeline has 21 command lines; it starts with `rm -rf %t && split-file %s %t` and finishes with `not %lld --thinlto-prefix-replace="%t/old/;%t/new/;%t/obj/" -dylib %t/old/subdir/1.o %t/old/subdir/2.o %t/old/3.o -o /dev/null 2>&1 | FileCh`.

## Dependencies
Requires x86 and uses `split-file`, `mkdir`, `opt -module-summary`, `%lld`, `ls`, and FileCheck.
Additional source-local dependency signals: constraints: REQUIRES: x86; tools: `opt`, `%lld`, `FileCheck`; split-file members: `f.ll`, `g.ll`, `empty.ll`.

## Integration Points
Covers distributed ThinLTO path remapping in the Mach-O LTO pipeline.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Incorrect prefix replacement writes backend indexes to unexpected paths or records stale object locations.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
`CHECK-NO-REPLACE`, replacement file existence, and linked-object FileCheck prefixes validate the path mapping.
Additional signals: check prefixes: `CHECK-NO-REPLACE`, `CHECK-REPLACE-OBJECT-PREFIX`, `CHECK-REPLACE-PREFIX`, `ERROR`; sample expected output: `REQUIRES: x86`; `RUN: rm -rf %t && split-file %s %t`; `RUN: mkdir -p %t/old/subdir`.
