# Research: sources/gcc/libgo/go/cmd/vet/all/whitelist/windows_amd64.txt

## Purpose
Platform or scope-specific allowlist for expected `go vet` diagnostics under `windows/amd64-specific vet whitelist. See readme.txt for details.`.

## Important APIs/Data Structures
The file is an unordered line-based baseline with 7 diagnostic entries. Categories visible here are frame/offset diagnostics, missing return writes, missing Go declarations, cross-package assembly. Representative entries include runtime/sys_windows_amd64.s: [amd64] ctrlhandler: 16(SP) should be _type+0(FP), runtime/sys_windows_amd64.s: [amd64] ctrlhandler: RET without writing to 4-byte ret+8(FP), runtime/sys_windows_amd64.s: [amd64] callbackasm1: function callbackasm1 missing Go declaration.

## Control Flow
There is no executable flow inside the file. Matching is declarative: the vet test runner produces diagnostics, strips line numbers, and compares the multiset of resulting lines against this whitelist.

## Dependencies
The whitelist depends on vet output text, target-specific assembly/runtime sources, and placeholder tokens such as `[GOARCH]` or concrete architecture tags staying consistent.

## Integration Points
It integrates with `cmd/vet/all` regression tests, especially the checks that intentionally tolerate known assembly false positives, ABI-specific frame complaints, or compatibility-preserved API signatures.

## Risks
stale entries can hide real regressions if upstream code is fixed but the whitelist is not cleaned up; textual diagnostics are brittle to wording changes in vet analyzers; many entries are tied to assembly analysis limitations, so analyzer improvements can invalidate large portions of the file at once.

## Test/Build Signals
Notable test/build signals are the 7 preserved diagnostics, dominant categories `frame/offset diagnostics=1, missing return writes=2, missing Go declarations=3, cross-package assembly=1`, and concrete file references such as runtime/sys_windows_amd64.s: [amd64] ctrlhandler: 16(SP) should be _type+0(FP), runtime/sys_windows_amd64.s: [amd64] ctrlhandler: RET without writing to 4-byte ret+8(FP), runtime/sys_windows_amd64.s: [amd64] callbackasm1: function callbackasm1 missing Go declaration.
