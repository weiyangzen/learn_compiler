# Research: sources/gcc/libgo/go/cmd/vet/all/whitelist/all.txt

## Purpose
Platform or scope-specific allowlist for expected `go vet` diagnostics under `Non-platform-specific vet whitelist. See readme.txt for details.`.

## Important APIs/Data Structures
The file is an unordered line-based baseline with 27 diagnostic entries. Categories visible here are signature mismatches, cross-package assembly, missing Go declarations, other, struct tag diagnostics, unreachable code. Representative entries include go/types/scope.go: method WriteTo(w io.Writer, n int, recurse bool) should have signature WriteTo(io.Writer) (int64, error), runtime/asm_ARCHSUFF.s: [GOARCH] cannot check cross-package assembly function: call is in package reflect, internal/bytealg/equal_ARCHSUFF.s: [GOARCH] cannot check cross-package assembly function: Equal is in package bytes.

## Control Flow
There is no executable flow inside the file. Matching is declarative: the vet test runner produces diagnostics, strips line numbers, and compares the multiset of resulting lines against this whitelist.

## Dependencies
The whitelist depends on vet output text, target-specific assembly/runtime sources, and placeholder tokens such as `[GOARCH]` or concrete architecture tags staying consistent.

## Integration Points
It integrates with `cmd/vet/all` regression tests, especially the checks that intentionally tolerate known assembly false positives, ABI-specific frame complaints, or compatibility-preserved API signatures.

## Risks
stale entries can hide real regressions if upstream code is fixed but the whitelist is not cleaned up; textual diagnostics are brittle to wording changes in vet analyzers; many entries are tied to assembly analysis limitations, so analyzer improvements can invalidate large portions of the file at once.

## Test/Build Signals
Notable test/build signals are the 27 preserved diagnostics, dominant categories `signature mismatches=11, cross-package assembly=6, missing Go declarations=1, other=2, struct tag diagnostics=4, unreachable code=2, frame/offset diagnostics=1`, and concrete file references such as go/types/scope.go: method WriteTo(w io.Writer, n int, recurse bool) should have signature WriteTo(io.Writer) (int64, error), runtime/asm_ARCHSUFF.s: [GOARCH] cannot check cross-package assembly function: call is in package reflect, internal/bytealg/equal_ARCHSUFF.s: [GOARCH] cannot check cross-package assembly function: Equal is in package bytes.
