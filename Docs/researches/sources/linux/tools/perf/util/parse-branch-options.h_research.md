# Research: sources/linux/tools/perf/util/parse-branch-options.h

## Purpose
`parse-branch-options.h` declares branch stack option parsing helpers for command-line and event-term users.

## Important APIs/data structures
The header declares `parse_branch_str(const char *str, __u64 *mode)` and `parse_branch_stack(const struct option *opt, const char *str, int unset)`. It forward-declares `struct option` and relies on `__u64` from included build context.

## Control flow
Callers pass a textual branch filter string to `parse_branch_str` or use `parse_branch_stack` as a subcmd parse-options callback. On success, the output mask contains kernel `PERF_SAMPLE_BRANCH_*` bits.

## Dependencies
It depends on the implementation file for token mapping and on parse-options users for callback invocation.

## Integration points
This header is included by parse-events and command implementations that accept branch stack filters.

## Risks
The callback mutates the target mask via `opt->value`, so the pointed storage must be a valid `__u64`. There is no structure-level validation in the header.

## Test/build signals
Compile checks verify callback signature compatibility with subcmd parse-options. Runtime coverage comes from branch filter CLI and `branch_type=` event config parsing.
