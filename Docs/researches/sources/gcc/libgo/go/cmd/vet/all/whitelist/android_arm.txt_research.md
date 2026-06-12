# Research: sources/gcc/libgo/go/cmd/vet/all/whitelist/android_arm.txt

## Purpose
Platform or scope-specific allowlist for expected `go vet` diagnostics under `android/arm-specific vet whitelist. See readme.txt for details.`.

## Important APIs/Data Structures
The file is an unordered line-based baseline with 3 diagnostic entries. Categories visible here are frame/offset diagnostics, missing Go declarations. Representative entries include runtime/sys_linux_arm.s: [arm] clone: 12(R13) should be stk+4(FP), runtime/sys_linux_arm.s: [arm] clone: 8(R13) should be flags+0(FP), runtime/sys_linux_arm.s: [arm] read_tls_fallback: function read_tls_fallback missing Go declaration.

## Control Flow
There is no executable flow inside the file. Matching is declarative: the vet test runner produces diagnostics, strips line numbers, and compares the multiset of resulting lines against this whitelist.

## Dependencies
The whitelist depends on vet output text, target-specific assembly/runtime sources, and placeholder tokens such as `[GOARCH]` or concrete architecture tags staying consistent.

## Integration Points
It integrates with `cmd/vet/all` regression tests, especially the checks that intentionally tolerate known assembly false positives, ABI-specific frame complaints, or compatibility-preserved API signatures.

## Risks
stale entries can hide real regressions if upstream code is fixed but the whitelist is not cleaned up; textual diagnostics are brittle to wording changes in vet analyzers; many entries are tied to assembly analysis limitations, so analyzer improvements can invalidate large portions of the file at once.

## Test/Build Signals
Notable test/build signals are the 3 preserved diagnostics, dominant categories `frame/offset diagnostics=2, missing Go declarations=1`, and concrete file references such as runtime/sys_linux_arm.s: [arm] clone: 12(R13) should be stk+4(FP), runtime/sys_linux_arm.s: [arm] clone: 8(R13) should be flags+0(FP), runtime/sys_linux_arm.s: [arm] read_tls_fallback: function read_tls_fallback missing Go declaration.
