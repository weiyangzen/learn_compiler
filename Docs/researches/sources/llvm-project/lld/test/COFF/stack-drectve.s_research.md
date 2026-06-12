# Research: sources/llvm-project/lld/test/COFF/stack-drectve.s

## Purpose
Validates that stack reserve and commit sizes specified through `.drectve` are propagated to the PE optional header. This exercises object-embedded linker directives rather than command-line `/stack`.

## Important APIs/Data Structures
`llvm-mc`, `lld-link`, `llvm-readobj --file-headers`, `.drectve`, `/stack`, `SizeOfStackReserve`, and `SizeOfStackCommit`.

## Control Flow
The assembly embeds linker directives for stack sizes, produces an object, links an executable with `main`, and checks the file headers. The expected decimal values correspond to the reserve and commit sizes encoded in the directive section.

## Dependencies
Depends on directive-section parsing, driver option merging, and PE optional-header emission. It uses x86_64 COFF assembly and the standard readobj file-header dumper.

## Integration Points
Covers the compiler/object-file-to-linker command channel for stack configuration. This matters for objects produced by toolchains that pass default runtime options through `.drectve` instead of explicit build-system flags.

## Risks
Ignoring `.drectve` stack values changes runtime thread stack behavior without an explicit command-line symptom. Misparsing reserve vs commit order could produce an executable that starts but fails under stack pressure.

## Test/Build Signals
The header must report `SizeOfStackReserve: 20480` and `SizeOfStackCommit: 12288`.
