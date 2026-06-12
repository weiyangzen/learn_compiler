# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/filters/route.json

## Purpose

`route.json` defines tc-testing coverage for the legacy `route` classifier. Its nine cases exercise route tags, `from`, `to`, `fromif`, actions, listing, deletion, and class-reference protection after filter replacement.

## Important APIs/Data Structures

The file is a JSON array of case records using tc-testing fields such as `setup`, `cmdUnderTest`, `expExitCode`, `verifyCmd`, `matchPattern`, and `teardown`. The tested API is `tc filter add|show|ls|del` with `route`, `parent ffff:`, `protocol ip`, `prio`, route selectors `from`, `to`, and `fromif`, plus `classid` and action chains using `reclassify`, `continue`, `pipe`, `skbedit mark`, and `gact drop`.

## Control Flow

Most cases configure ingress state on `$DEV1`, add a route filter, list filters under `parent ffff:`, and match the resulting `flowid`, route tags, and action order. The deletion case first installs a route filter, deletes it using the same selector tuple, and verifies that the original route/action listing no longer matches. The class-reference case builds a class/filter relationship and expects `tc class delete` to fail with exit `2`, preserving the referenced class in `class show`.

## Dependencies

The tests require `nsPlugin`, `$TC`, `$DEV1`, ingress qdisc support, `cls_route`, `act_gact`, `act_skbedit`, and classful qdisc setup in cases that reference DRR classes. They also depend on tc retaining route classifier output fields such as `flowid`, `to`, `from`, `fromif`, `chain`, and action order text.

## Integration Points

The file links route classifier parsing with ingress attachment, action sequencing, class reference accounting, and delete semantics. The replacement/reference test is particularly tied to class lifecycle behavior because deleting a still-referenced class must be rejected.

## Risks

`route` is older classifier functionality, so coverage may be sensitive to module availability and output drift. Selector order in regexes can fail if iproute2 changes pretty-print order. The class-reference test depends on correct setup cleanup; otherwise a leftover class may hide a failed reference check.

## Test/Build Signals

Signals include valid JSON, nine collected route tests, eight expected success exits and one expected exit `2`, correct `filter ls/show` output for route selectors, and selftest execution in a namespace where route classifier and required action modules are available.
