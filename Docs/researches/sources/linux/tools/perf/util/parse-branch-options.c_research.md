# Research: sources/linux/tools/perf/util/parse-branch-options.c

## Purpose
`parse-branch-options.c` parses branch stack sampling option strings into `PERF_SAMPLE_BRANCH_*` bitmasks used in `perf_event_attr.branch_sample_type`.

## Important APIs/data structures
`struct branch_mode` maps textual option names such as `u`, `k`, `any_call`, `cond`, `save_type`, `hw_index`, and `counter` to kernel branch sampling flags. Public APIs are `parse_branch_str` and `parse_branch_stack`.

## Control flow
`parse_branch_str` duplicates the input, splits it on commas, matches each token case-insensitively against `branch_modes`, and ORs the matching mode into the caller-provided mask. A null string defaults to `PERF_SAMPLE_BRANCH_ANY`. If only privilege level bits are present, it also defaults the branch class to ANY. `parse_branch_stack` is the parse-options callback and rejects attempts to set branch mode twice.

## Dependencies
It depends on perf debug output, event/kernel branch flag definitions, subcmd parse-options, stdlib, and string helpers.

## Integration points
`parse-events.c` uses `parse_branch_str` for `branch_type=...` event terms, and command-line parsing uses `parse_branch_stack` for branch filter options.

## Risks
Unknown tokens fail the whole parse after partially updating `*mode`; callers should initialize and discard on error. The "only privilege level mask" defaulting can surprise users expecting privilege-only filtering with no branch class.

## Test/build signals
Tests should cover null input, comma lists, duplicate command-line usage through `parse_branch_stack`, unknown names, and branch terms inside event config strings.
