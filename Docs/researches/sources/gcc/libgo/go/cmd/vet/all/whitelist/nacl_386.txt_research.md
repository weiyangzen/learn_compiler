# Research: sources/gcc/libgo/go/cmd/vet/all/whitelist/nacl_386.txt

## Purpose
Platform or scope-specific allowlist for expected `go vet` diagnostics under `nacl/386-specific vet whitelist. See readme.txt for details.`.

## Important APIs/Data Structures
The file is an unordered line-based baseline with 11 diagnostic entries. Categories visible here are cross-package assembly, missing Go declarations, frame/offset diagnostics, unknown-variable diagnostics. Representative entries include runtime/sys_nacl_386.s: [386] cannot check cross-package assembly function: naclWrite is in package syscall, runtime/sys_nacl_386.s: [386] cannot check cross-package assembly function: now is in package syscall, runtime/sys_nacl_386.s: [386] nacl_clock_gettime: function nacl_clock_gettime missing Go declaration.

## Control Flow
There is no executable flow inside the file. Matching is declarative: the vet test runner produces diagnostics, strips line numbers, and compares the multiset of resulting lines against this whitelist.

## Dependencies
The whitelist depends on vet output text, target-specific assembly/runtime sources, and placeholder tokens such as `[GOARCH]` or concrete architecture tags staying consistent.

## Integration Points
It integrates with `cmd/vet/all` regression tests, especially the checks that intentionally tolerate known assembly false positives, ABI-specific frame complaints, or compatibility-preserved API signatures.

## Risks
stale entries can hide real regressions if upstream code is fixed but the whitelist is not cleaned up; textual diagnostics are brittle to wording changes in vet analyzers; many entries are tied to assembly analysis limitations, so analyzer improvements can invalidate large portions of the file at once.

## Test/Build Signals
Notable test/build signals are the 11 preserved diagnostics, dominant categories `cross-package assembly=2, missing Go declarations=2, frame/offset diagnostics=5, unknown-variable diagnostics=2`, and concrete file references such as runtime/sys_nacl_386.s: [386] cannot check cross-package assembly function: naclWrite is in package syscall, runtime/sys_nacl_386.s: [386] cannot check cross-package assembly function: now is in package syscall, runtime/sys_nacl_386.s: [386] nacl_clock_gettime: function nacl_clock_gettime missing Go declaration.
