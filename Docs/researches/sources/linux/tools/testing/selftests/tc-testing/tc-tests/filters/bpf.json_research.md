# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/filters/bpf.json

## Purpose

`bpf.json` defines tc-testing coverage for the `bpf` filter classifier. It checks classic BPF bytecode add, invalid bytecode rejection, eBPF object-file section loading, replacement, deletion, and listing of multiple BPF filters.

## Important APIs and Data Structures

- Test objects use `id`, `name`, `category`, `plugins`, `setup`, `cmdUnderTest`, `expExitCode`, `verifyCmd`, `matchPattern`, `matchCount`, and `teardown`.
- The category is `filter/bpf-filter`; cases require `nsPlugin`, with two object-file tests expressing the requirement as an array rather than a string.
- The command API is `$TC filter add|replace|del|show|get dev $DEV1 parent ffff: handle N protocol ip prio 100 bpf ...`.
- cBPF tests use inline `bytecode` strings.
- eBPF tests use `object-file $EBPFDIR/action-ebpf section action-ok` or `section action-ko`.
- Verification matches rendered bytecode for cBPF and `action-ebpf:[section]` plus a 16-hex-character tag, optionally followed by `jited`, for eBPF.

## Control Flow

All tests attach an ingress qdisc to `$DEV1`, run the filter command, verify state, and delete the ingress qdisc. The valid cBPF case adds bytecode and expects one matching dump. The invalid cBPF case changes an opcode in the bytecode, expects exit code `2`, and expects no matching installed filter. The eBPF valid and invalid cases load different sections from `$EBPFDIR/action-ebpf`, expecting success for `action-ok` and failure for `action-ko`.

Replacement seeds a cBPF filter, replaces it with bytecode matching a different EtherType value, and verifies the new bytecode. Deletion seeds a cBPF filter, deletes by handle/protocol/priority/classifier, and verifies absence. Listing seeds three cBPF filters with different handles and bytecode values, then verifies that `filter show` returns three BPF filter entries.

## Dependencies

The file depends on `$TC`, `$DEV1`, `$EBPFDIR`, namespace setup from `nsPlugin`, ingress qdisc support, and tc support for both cBPF bytecode and eBPF object-file loading. The eBPF cases depend on the `action-ebpf` test object being present under `$EBPFDIR` with the expected sections.

## Integration Points

These cases integrate tc filter management with BPF program loading and display. They test both inline classic BPF parser behavior and eBPF object loader behavior through the same classifier family. The replace/delete/list tests also exercise common filter lifecycle behavior for BPF filters under an ingress parent.

## Risks

The `plugins.requires` field is not shaped consistently: most cases use a string and the object-file tests use a one-element array. Consumers of the JSON must tolerate both. Output matching depends on bytecode being dumped exactly as entered and on eBPF program tags being printed as 16 lowercase hex characters, with optional JIT state. Invalid bytecode and invalid section cases expect different nonzero statuses, `2` and `1`, so runner logic must not collapse all failures into one code.

## Test and Build Signals

Signals include successful JSON loading of all 7 cases, correct ingress qdisc setup and teardown, expected exit codes `0`, `1`, and `2`, exact cBPF bytecode rendering after add and replace, zero matches after rejected add or delete, one match for valid single-filter cases, and three matches for the list case.
