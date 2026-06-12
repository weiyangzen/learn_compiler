# Research: sources/linux/tools/testing/selftests/tc-testing/action.c

## Purpose
`action.c` is a minimal eBPF action program used by tc-testing BPF action cases. It supplies a known-good and known-bad section for tests that load object-file actions through `tc`.

## Important APIs/Data Structures
The file uses BPF section annotations and `struct __sk_buff` program signatures. The valid action section returns a tc action code expected by the BPF action tests, while the invalid section is intentionally rejected by verifier or tc loading behavior.

## Control Flow
There is no userspace control flow. The BPF functions are entry points selected by tc using object-file section names referenced in `bpf.json`, such as `action-ok` and `action-ko`.

## Dependencies
It depends on the eBPF build path for selftests, kernel BPF verifier behavior, and tc's ability to load BPF object files. The installed artifact is referenced by `$EBPFDIR/action-ebpf`.

## Integration Points
`tc-tests/actions/bpf.json` uses this compiled object for eBPF add/replace test cases. The tc-testing Makefile includes `action-ebpf` in `TEST_FILES` so the binary asset is available at runtime.

## Risks
The tests depend on section names and verifier behavior staying stable. Any change to return values, section naming, or object install path can invalidate BPF JSON expectations.

## Test/Build Signals
Build success should produce the action eBPF object. Runtime success is visible in BPF action tests that add a valid object section and reject an invalid one.
