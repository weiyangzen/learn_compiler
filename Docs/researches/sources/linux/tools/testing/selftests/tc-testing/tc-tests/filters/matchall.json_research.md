# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/filters/matchall.json

## Purpose

`matchall.json` defines tc-testing coverage for the `matchall` classifier on ingress and egress qdiscs. Its 22 cases validate protocol selection, filter handles, priorities, actions, class IDs, deletion by filter or chain, skip flags, and filter retrieval.

## Important APIs/Data Structures

The file is a JSON array of tc-testing case objects. Each object uses `id`, `name`, `category`, `plugins.requires`, `setup`, `cmdUnderTest`, `expExitCode`, `verifyCmd`, `matchPattern`, `matchCount`, and `teardown`. The command surface is `tc filter add|get|show|del` with `matchall`, parent handles `ffff:` and `1:`, `protocol ip|ipv4|ipv6|all`, `prio`, `handle`, `classid`, `chain`, and actions such as `ok`, `pass`, `drop`, `continue`, `reclassify`, and `police`.

## Control Flow

Most tests create an ingress or egress qdisc, run one `tc filter` command, then query the expected filter listing with a regex. Positive cases expect exit `0`; invalid class IDs expect exit `1`; incompatible software/hardware skip combinations with `police` expect exit `2`; priorities above the 16-bit maximum expect exit `255`. Deletion cases preinstall one or more filters in `setup`, delete a target filter or chain, and verify that the deleted pattern is absent or that remaining filters still list correctly.

## Dependencies

The cases require `nsPlugin`, `$TC`, `$DUMMY`, and kernel/iproute2 support for `cls_matchall`, ingress qdiscs, classful egress parents, and generic actions. Some tests depend on action modules such as `gact` and `police`, plus tc output wording for `skip_hw`, `not_in_hw`, `flowid`, `ref`, and `bind`.

## Integration Points

These tests integrate classifier behavior with qdisc setup, tc action binding, chain deletion, and `filter get` handling. They exercise both ingress `parent ffff:` and an egress classful parent `1:`, so regressions can surface in classifier parsing, netlink validation, action attachment, or qdisc-parent lookup.

## Risks

The regexes are sensitive to tc output formatting, especially protocol aliases where `ipv4` is printed as `ip`. Hardware offload availability can affect `skip_sw`/`skip_hw` behavior, so these cases intentionally expect rejection when the filter/action flag combination is unsupported. Deletion tests rely on setup state isolation; stale filters would make match counts misleading.

## Test/Build Signals

Useful signals are a valid JSON parse, 22 collected tests under categories `filter` and `matchall`, expected exit distribution of 16 successes, one exit `1`, three exit `2`, and two exit `255`, plus successful execution through `tools/testing/selftests/tc-testing` with `nsPlugin` enabled.
