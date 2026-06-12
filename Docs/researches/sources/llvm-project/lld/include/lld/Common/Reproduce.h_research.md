# Research: sources/llvm-project/lld/include/lld/Common/Reproduce.h

## Purpose
Declares helpers for building reproducer archives and stable command-line representations.

## Important APIs/Data Structures
`relativeToRoot`, `quote`, and `toString(const opt::Arg &)` normalize paths and option spelling for reproducer records.

## Control Flow
Reproducer code converts input paths to archive-relative names, quotes command fragments when necessary, and serializes parsed options.

## Dependencies
Depends on common LLVM imports, LLVM `StringRef`, `Error`, and option argument declarations.

## Integration Points
Used by drivers that implement `--reproduce` or equivalent options, including the MinGW translation path.

## Risks
Path handling must be portable and avoid collisions after stripping root separators. Incorrect quoting can make repro command lines fail.

## Test/Build Signals
Reproducer lit tests validate archive contents and command scripts; compilation catches API drift.
