# Research: sources/gcc/libgo/go/cmd/vet/all/whitelist/windows_386.txt

## Purpose
Platform or scope-specific allowlist for expected `go vet` diagnostics under `windows/386-specific vet whitelist. See readme.txt for details.`.

## Important APIs/Data Structures
The file is an unordered line-based baseline with 8 diagnostic entries. Categories visible here are frame/offset diagnostics, missing Go declarations, missing return writes, cross-package assembly. Representative entries include runtime/sys_windows_386.s: [386] profileloop: use of 4(SP) points beyond argument frame, runtime/sys_windows_386.s: [386] ctrlhandler: 4(SP) should be _type+0(FP), runtime/sys_windows_386.s: [386] setldt: function setldt missing Go declaration.

## Control Flow
There is no executable flow inside the file. Matching is declarative: the vet test runner produces diagnostics, strips line numbers, and compares the multiset of resulting lines against this whitelist.

## Dependencies
The whitelist depends on vet output text, target-specific assembly/runtime sources, and placeholder tokens such as `[GOARCH]` or concrete architecture tags staying consistent.

## Integration Points
It integrates with `cmd/vet/all` regression tests, especially the checks that intentionally tolerate known assembly false positives, ABI-specific frame complaints, or compatibility-preserved API signatures.

## Risks
stale entries can hide real regressions if upstream code is fixed but the whitelist is not cleaned up; textual diagnostics are brittle to wording changes in vet analyzers; many entries are tied to assembly analysis limitations, so analyzer improvements can invalidate large portions of the file at once.

## Test/Build Signals
Notable test/build signals are the 8 preserved diagnostics, dominant categories `frame/offset diagnostics=2, missing Go declarations=4, missing return writes=1, cross-package assembly=1`, and concrete file references such as runtime/sys_windows_386.s: [386] profileloop: use of 4(SP) points beyond argument frame, runtime/sys_windows_386.s: [386] ctrlhandler: 4(SP) should be _type+0(FP), runtime/sys_windows_386.s: [386] setldt: function setldt missing Go declaration.
