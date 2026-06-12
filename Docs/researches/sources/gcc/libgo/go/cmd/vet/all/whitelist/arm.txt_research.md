# Research: sources/gcc/libgo/go/cmd/vet/all/whitelist/arm.txt

## Purpose
Platform or scope-specific allowlist for expected `go vet` diagnostics under `arm-specific vet whitelist. See readme.txt for details.`.

## Important APIs/Data Structures
The file is an unordered line-based baseline with 12 diagnostic entries. Categories visible here are cross-package assembly, missing Go declarations. Representative entries include internal/bytealg/compare_arm.s: [arm] cannot check cross-package assembly function: Compare is in package bytes, internal/bytealg/compare_arm.s: [arm] cannot check cross-package assembly function: cmpstring is in package runtime, runtime/asm_arm.s: [arm] emptyfunc: function emptyfunc missing Go declaration.

## Control Flow
There is no executable flow inside the file. Matching is declarative: the vet test runner produces diagnostics, strips line numbers, and compares the multiset of resulting lines against this whitelist.

## Dependencies
The whitelist depends on vet output text, target-specific assembly/runtime sources, and placeholder tokens such as `[GOARCH]` or concrete architecture tags staying consistent.

## Integration Points
It integrates with `cmd/vet/all` regression tests, especially the checks that intentionally tolerate known assembly false positives, ABI-specific frame complaints, or compatibility-preserved API signatures.

## Risks
stale entries can hide real regressions if upstream code is fixed but the whitelist is not cleaned up; textual diagnostics are brittle to wording changes in vet analyzers; many entries are tied to assembly analysis limitations, so analyzer improvements can invalidate large portions of the file at once.

## Test/Build Signals
Notable test/build signals are the 12 preserved diagnostics, dominant categories `cross-package assembly=2, missing Go declarations=10`, and concrete file references such as internal/bytealg/compare_arm.s: [arm] cannot check cross-package assembly function: Compare is in package bytes, internal/bytealg/compare_arm.s: [arm] cannot check cross-package assembly function: cmpstring is in package runtime, runtime/asm_arm.s: [arm] emptyfunc: function emptyfunc missing Go declaration.
