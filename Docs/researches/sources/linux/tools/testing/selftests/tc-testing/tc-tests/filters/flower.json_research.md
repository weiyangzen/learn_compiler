# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/filters/flower.json

## Purpose

`flower.json` defines tc-testing stress and behavior cases for the `flower` classifier. It emphasizes large-scale batch operations, concurrent tc invocations, duplicate-key rejection, maximum handle handling, shared action reference counts, and terse dump output.

## Important APIs and Data Structures

- Test objects use `id`, `name`, `category`, `setup`, `cmdUnderTest`, `expExitCode`, `verifyCmd`, `matchPattern`, `matchCount`, and `teardown`.
- The shared category is `filter/flower/concurrency`; this file does not declare `plugins`.
- The command API includes `$TC -b`, `$TC -f -b`, `$TC filter add|show dev $DEV2 ingress ... flower ...`, and `$TC actions list action gact`.
- Batch fixture variables include `$BATCH_DIR` and `$BATCH_FILE`.
- Commands use `bash -c`, `find`, and `xargs -n 1 -P 10` to run multiple tc batch files in parallel.
- Flower match fields include MAC addresses, `ip_proto tcp`, source and destination IP addresses, and handle values including `0xffffffff`.

## Control Flow

The concurrency cases invoke prebuilt batch files from `$BATCH_DIR` to add, delete, replace, or mix operations across 10 parallel tc processes. Verification uses `$TC -s filter show dev $DEV2 ingress` and counts flower filter handles. One delete-race case uses `$TC -f -b` and expects exit code `123`, reflecting tolerated failures from forced concurrent deletion.

The non-batch cases add a maximum-handle flower filter and dump it, add one million filters sharing the same `gact drop` action and verify action reference and bind counts, attempt to add a duplicate flower key and expect failure, and check terse dump behavior using `$TC -br filter show`. The final terse case expects that a full key such as `dst_mac ...` is absent from terse output by setting `matchCount` to `0`.

## Dependencies

The file depends on `$TC`, `$DEV2`, `$BATCH_DIR`, `$BATCH_FILE`, `bash`, `find`, and `xargs`. It requires batch files prepared outside this JSON file and tc/kernel support for the `flower` classifier, ingress filters, and `gact` actions. Because there is no explicit plugin requirement in the JSON, any namespace or fixture setup must come from the broader tc-testing environment for this category.

## Integration Points

`flower.json` integrates tc batch execution, parallel process behavior, classifier insertion/deletion/replacement, action reference accounting, and terse output formatting. It is less about individual parser options and more about scalability and concurrency behavior for flower filters under ingress.

## Risks

The million-filter and 100k-range tests are resource intensive and sensitive to machine performance, timeout policy, memory availability, and kernel scalability. Parallel batch execution can produce nondeterministic ordering and expected race outcomes, especially for forced delete. The tests rely on external batch files being present and correctly generated. Regexes count generic flower handle lines, so they validate broad state more than exact per-filter content. Terse dump expectations are sensitive to changes in abbreviated output format.

## Test and Build Signals

Signals include successful loading of all 12 cases, expected exit codes `0`, `2`, and `123`, successful parallel batch execution with `xargs -P 10`, expected handle counts after add/replace/delete races, correct rejection of duplicate flower keys, correct maximum-handle dump, `gact` reference and bind counts reaching `1000000`, and terse output showing filter summaries without full key details where expected.
