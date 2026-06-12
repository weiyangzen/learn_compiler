# Research: sources/gcc/libgo/go/cmd/vet/all/whitelist/netbsd_386.txt

## Purpose
Platform or scope-specific allowlist for expected `go vet` diagnostics under `netbsd/386-specific vet whitelist. See readme.txt for details.`.

## Important APIs/Data Structures
The file is an unordered line-based baseline with 19 diagnostic entries. Categories visible here are missing Go declarations, frame/offset diagnostics, unknown-variable diagnostics. Representative entries include runtime/sys_netbsd_ARCHSUFF.s: [GOARCH] settls: function settls missing Go declaration, runtime/sys_netbsd_386.s: [386] sigreturn_tramp: use of 140(SP) points beyond argument frame, runtime/sys_netbsd_386.s: [386] sigreturn_tramp: use of 4(SP) points beyond argument frame.

## Control Flow
There is no executable flow inside the file. Matching is declarative: the vet test runner produces diagnostics, strips line numbers, and compares the multiset of resulting lines against this whitelist.

## Dependencies
The whitelist depends on vet output text, target-specific assembly/runtime sources, and placeholder tokens such as `[GOARCH]` or concrete architecture tags staying consistent.

## Integration Points
It integrates with `cmd/vet/all` regression tests, especially the checks that intentionally tolerate known assembly false positives, ABI-specific frame complaints, or compatibility-preserved API signatures.

## Risks
stale entries can hide real regressions if upstream code is fixed but the whitelist is not cleaned up; textual diagnostics are brittle to wording changes in vet analyzers; many entries are tied to assembly analysis limitations, so analyzer improvements can invalidate large portions of the file at once.

## Test/Build Signals
Notable test/build signals are the 19 preserved diagnostics, dominant categories `missing Go declarations=2, frame/offset diagnostics=14, unknown-variable diagnostics=3`, and concrete file references such as runtime/sys_netbsd_ARCHSUFF.s: [GOARCH] settls: function settls missing Go declaration, runtime/sys_netbsd_386.s: [386] sigreturn_tramp: use of 140(SP) points beyond argument frame, runtime/sys_netbsd_386.s: [386] sigreturn_tramp: use of 4(SP) points beyond argument frame.
