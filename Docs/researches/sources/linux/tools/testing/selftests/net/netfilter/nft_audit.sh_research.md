# Research: sources/linux/tools/testing/selftests/net/netfilter/nft_audit.sh

## Purpose
`nft_audit.sh` verifies that nftables operations emit expected netfilter audit records. It compares normalized audit output against expected table, family, entry-count, and operation summaries.

## Important APIs/Data Structures
The script uses `./audit_logread` to capture normalized audit lines, temporary files for logs and generated rule batches, and `do_test <cmd> <expected-log>` as the assertion primitive. `summarize_logs()` folds adjacent audit lines with matching prefix/suffix by summing `entries=`.

## Control Flow
It skips if `auditd` is running or if `nft` lacks required reset syntax, then re-execs in a fresh network namespace. It launches `audit_logread`, flushes the ruleset, and executes many nft operations: adding tables/chains/rules/sets/elements/objects, resetting rules/elements/counters/quotas, and deleting or flushing rules, chains, sets, and elements. Each operation is diffed against expected audit summaries.

## Dependencies
It requires `nft`, `unshare`, the generated `audit_logread` helper, audit netlink permissions, and no active audit daemon consuming audit events.

## Integration Points
This shell test is tightly coupled to `audit_logread.c`, which filters variable audit fields so shell-level expectations remain stable.

## Risks
Expected audit operation names and entry counts are exact and may need updates when nftables audit aggregation changes. The script decrements `RC` on failure, resulting in a nonzero negative exit value modulo shell status.

## Test/Build Signals
Each command prints `testing for cmd: ... OK` or `FAIL` with a compact diff. Exit `0` indicates all audit records matched.
