# Research: sources/llvm-project/lld/test/COFF/start-lib-cmd-diagnostics.ll

## Purpose
Checks command-line diagnostics for malformed `/start-lib` and `/end-lib` usage. It focuses on parser state errors, not on lazy loading itself.

## Important APIs/Data Structures
`llc`, `lld-link`, `-start-lib`, `-end-lib`, COFF driver argument scanning, and FileCheck diagnostics.

## Control Flow
A minimal object is produced from IR so the linker has at least one normal input. One link passes a stray `-end-lib`, and another passes nested `-start-lib`; both commands run under `not` and must fail with targeted diagnostics.

## Dependencies
Depends on COFF driver argument parsing, start-lib state tracking, and diagnostic text stability. It does not depend on archive contents or symbol resolution because the malformed boundaries should be caught earlier.

## Integration Points
Protects the user-facing command parser for lazy object group boundaries. The larger `start-lib.ll` test covers valid semantics; this file ensures invalid command shapes fail before they can create confusing lazy input state.

## Risks
Unclear diagnostics make build-system mistakes hard to fix; accepting malformed nesting can corrupt lazy loading semantics or make following input files appear to belong to the wrong group.

## Test/Build Signals
Expected output contains `stray -end-lib` and `nested -start-lib`, each from the corresponding failing command.
