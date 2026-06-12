# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/actions/bpf.json

## Purpose
`bpf.json` is a tc-testing catalog for `tc action bpf`. It validates adding, replacing, deleting, listing, and flushing classic BPF and eBPF actions, including invalid bytecode, invalid object sections, duplicate indexes, invalid index ranges, cookies, and invalid `goto chain` control.

## Important APIs/Data Structures
The file is a JSON array of 12 tdc test objects. Each object uses the standard fields `id`, `name`, `category`, `setup`, `cmdUnderTest`, `expExitCode`, `verifyCmd`, `matchPattern`, `matchCount`, and `teardown`. Categories are `actions` and `bpf`; expected exits are success `0` and failure `255`. eBPF tests reference `$EBPFDIR/action-ebpf` sections `action-ok` and `action-ko`.

## Control Flow
For each case, tdc flushes existing BPF actions, runs the command under test, checks the expected exit code, executes `tc action get/list`, matches output with a regex, and flushes actions in teardown. Positive cases expect one or more matching action records; negative cases expect command failure or zero matches.

## Dependencies
The catalog depends on iproute2 `tc`, kernel BPF action support, classic BPF bytecode parsing, eBPF object loading, the compiled `action-ebpf` asset, and the tdc variable substitutions `$TC` and `$EBPFDIR`.

## Integration Points
The tc-testing Makefile installs both the JSON catalog tree and `action-ebpf`. The tests exercise the kernel tc action API through iproute2 and use the generic tdc JSON schema documented under `creating-testcases`.

## Risks
Regexes match human-readable tc output, including optional JIT text and generated BPF ids/tags, so output format changes can break tests. eBPF cases depend on verifier behavior for the intentionally bad section. Some setup and teardown commands accept multiple exit codes to tolerate already-empty state.

## Test/Build Signals
Passing the catalog means BPF action operations return expected exit codes and tc output matches the expected action state. Build/install must provide the eBPF object file at the configured `$EBPFDIR`.
