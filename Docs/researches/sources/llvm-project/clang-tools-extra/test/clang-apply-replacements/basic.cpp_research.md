# Research: sources/llvm-project/clang-tools-extra/test/clang-apply-replacements/basic.cpp

## Purpose
Lit test for basic clang-apply-replacements behavior, including applying YAML replacements and optional removal of change-description files.

## Important APIs/Data Structures
`RUN:` commands, `%t.dir` temporary directories, `%S` source substitutions, `sed`, `grep`, `cp`, `chmod`, `diff`, `ls`, `FileCheck`, and the `clang-apply-replacements` executable.

## Control Flow
The test prepares fixture inputs, substitutes `$(path)` placeholders where needed, invokes clang-apply-replacements, and validates output or diagnostics. It contains 10 lit command line(s).

## Dependencies
Depends on the adjacent `Inputs` files listed in the work item, LLVM lit substitutions, shell utilities, FileCheck, and the built `clang-apply-replacements` binary.

## Integration Points
Runs under `clang-tools-extra/test` as a command-line regression test for the replacement applicator and its conflict/formatting/file-cleanup policies.

## Risks
The test is offset-sensitive; fixture edits can invalidate YAML offsets or expected diagnostics. Shell substitutions and path normalization also affect portability.

## Test/Build Signals
Pass signals are successful FileCheck/diff comparisons or expected `not clang-apply-replacements` failures for negative cases.
