# Research: sources/llvm-project/lld/test/COFF/thinlto.ll

## Purpose
Basic ThinLTO COFF link test covering saved native object emission, LTO job-count option parsing, and archive path usability.

## Important APIs/Data Structures
`opt -thinlto-bc`, `lld-link /lldsavetemps`, `/opt:lldltojobs=`, `llvm-nm`, and `lld-link /lib`.

## Control Flow
The test links a main module that calls `foo` from another bitcode module, checks the saved backend object has no unresolved `foo`, repeats with several valid job-count options, checks an invalid job count diagnostic, and verifies saved temps still work when a library stores a full path to a member.

## Dependencies
Depends on ThinLTO backend execution, LLD option parsing, native object emission, and library creation.

## Integration Points
Covers everyday COFF ThinLTO operation and diagnostic behavior for parallel backend configuration.

## Risks
Invalid job parsing can silently choose a wrong parallelism level; saved-temp path bugs can break archive-based ThinLTO builds.

## Test/Build Signals
`llvm-nm` must not report unresolved `foo`, valid job counts must link, and invalid `foo` job count must emit an error.
