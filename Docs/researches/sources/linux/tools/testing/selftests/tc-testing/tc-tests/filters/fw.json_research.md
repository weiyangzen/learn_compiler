# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/filters/fw.json

## Purpose

`fw.json` defines tc-testing coverage for the `fw` filter classifier. It exercises firewall-mark filter creation, action attachment by inline action or reference, handle and mask parsing, classid and flowid handling, protocol selection, deletion forms, replacement behavior, policing actions, and class deletion interactions.

## Important APIs and Data Structures

- Test objects use `id`, `name`, `category`, `plugins`, `setup`, `cmdUnderTest`, `expExitCode`, `verifyCmd`, `matchPattern`, `matchCount`, and `teardown`.
- The category is `filter/fw`; all cases require `nsPlugin`.
- The main command API is `$TC filter add|del|replace dev $DEV1 parent ... fw ...`, with one class operation `$TC class delete dev $DEV1 parent 10: classid 10:1`.
- Common parameters include `parent`, `handle`, `prio`, `protocol`, `classid`, `flowid`, `chain`, `mask`, `index`, and action syntax.
- Actions include `ok`, `continue`, `pipe`, `drop`, `reclassify`, `jump 10`, `goto chain 5`, `gact index 1`, and `police rate ...`.
- Fixtures mostly use ingress parent `ffff:`, with some classful `10:` setup for class deletion and nil classid replacement tests.

## Control Flow

Most cases add ingress on `$DEV1`, optionally seed referenced actions or classes, run the command under test, verify with `filter get` or `filter show`, and tear down the qdisc or class state. Early cases check priority bounds and supported action outcomes, including adding filters that bind preexisting `gact` actions by index. Cookie tests validate accepted and rejected cookie lengths.

Handle and mask cases cover decimal and hex values, maximum 32-bit boundaries, combined handle/mask syntax, and missing or invalid mandatory parameters. Classid and flowid cases check valid class assignment, root class IDs, truncation of long classid-like values, invalid class IDs, and ordering where `flowid` and `classid` both appear. Protocol cases cover `ip`, `ipv6`, `arp`, `802_3`, invalid `igmp`, and a conflicting priority scenario. Later cases delete entire or selected fw filters, reject invalid delete selectors, replace action/classid/index fields, and test behavior when deleting a class referenced by an fw filter after replacement.

## Dependencies

The file depends on `$TC`, `$DEV1`, namespace setup via `nsPlugin`, ingress qdisc support, the `fw` classifier, and action support for `gact` and `police`. Class-related cases depend on qdisc/class setup in their `setup` arrays and on tc class deletion behavior for referenced classes.

## Integration Points

`fw.json` integrates fw classifier parsing with shared tc filter lifecycle operations, action binding, classful traffic control concepts, protocol-specific filter tables, and action reference handling. It is a broad compatibility file for `tc filter ... fw`, covering both parser-level validation and stateful update/delete behavior.

## Risks

Many cases depend on exact exit codes `1`, `2`, or `255` for invalid syntax, invalid selectors, and conflicting operations. Regexes are coupled to dump spelling for handles, masks, class IDs, flow IDs, protocols, action references, and police parameters. The file includes boundary tests for priorities, 32-bit handles, and masks, making parser overflow behavior important. Class replacement and class deletion cases can be sensitive to setup order and lingering qdisc/class state if teardown fails.

## Test and Build Signals

Signals include successful loading of all 62 cases, expected exit codes `0`, `1`, `2`, and `255`, clean namespace and qdisc setup/teardown, correct action dump output for inline and referenced actions, correct rejection of invalid handles, masks, parent IDs, class IDs, protocols, and delete selectors, and stable behavior for replace operations and class deletion after fw references.
