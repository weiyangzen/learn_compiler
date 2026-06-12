# Research: sources/gcc/libgo/go/cmd/vet/all/whitelist/nacl_amd64p32.txt

## Purpose
Platform or scope-specific allowlist for expected `go vet` diagnostics under `nacl/amd64p32-specific vet whitelist. See readme.txt for details.`.

## Important APIs/Data Structures
The file is an unordered line-based baseline with 18 diagnostic entries. Categories visible here are cross-package assembly, frame/offset diagnostics, unknown-variable diagnostics, missing Go declarations, missing return writes. Representative entries include internal/bytealg/compare_amd64p32.s: [amd64p32] cannot check cross-package assembly function: Compare is in package bytes, internal/bytealg/compare_amd64p32.s: [amd64p32] cannot check cross-package assembly function: cmpstring is in package runtime, runtime/asm_amd64p32.s: [amd64p32] morestack: use of 8(SP) points beyond argument frame.

## Control Flow
There is no executable flow inside the file. Matching is declarative: the vet test runner produces diagnostics, strips line numbers, and compares the multiset of resulting lines against this whitelist.

## Dependencies
The whitelist depends on vet output text, target-specific assembly/runtime sources, and placeholder tokens such as `[GOARCH]` or concrete architecture tags staying consistent.

## Integration Points
It integrates with `cmd/vet/all` regression tests, especially the checks that intentionally tolerate known assembly false positives, ABI-specific frame complaints, or compatibility-preserved API signatures.

## Risks
stale entries can hide real regressions if upstream code is fixed but the whitelist is not cleaned up; textual diagnostics are brittle to wording changes in vet analyzers; many entries are tied to assembly analysis limitations, so analyzer improvements can invalidate large portions of the file at once.

## Test/Build Signals
Notable test/build signals are the 18 preserved diagnostics, dominant categories `cross-package assembly=4, frame/offset diagnostics=3, unknown-variable diagnostics=7, missing Go declarations=3, missing return writes=1`, and concrete file references such as internal/bytealg/compare_amd64p32.s: [amd64p32] cannot check cross-package assembly function: Compare is in package bytes, internal/bytealg/compare_amd64p32.s: [amd64p32] cannot check cross-package assembly function: cmpstring is in package runtime, runtime/asm_amd64p32.s: [amd64p32] morestack: use of 8(SP) points beyond argument frame.
