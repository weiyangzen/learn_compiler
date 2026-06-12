# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/qdiscs/prio.json

## Purpose
TDC declarative test catalog for prio qdisc handles, bands, priomap validation, duplicate/delete cases, and class display. It contains 15 cases in categories `prio, qdisc` with IDs `ddd9, aa71, db37, 39d8, 5769, fe0f, 1f91, d248, 1d0e, 1971, d88a, 5948, 6c0a, 0175, 2410`.

## Important APIs/Data Structures
Each array element is a TDC case dictionary with fields such as `id`, `name`, `category`, `plugins.requires`, `setup`, `cmdUnderTest`, `expExitCode`, `verifyCmd`, `matchPattern` or `matchJSON`, `matchCount`, and `teardown`. The file relies on TDC template names such as `$TC`, `$DUMMY`, `$ETH`, `$DEV1`, and namespace-provided devices. Plugin requirements: `nsPlugin`.

## Control Flow
`tdc.py` loads the JSON, expands command templates, runs 4 setup commands across the file before selected case commands, executes representative commands including `$TC qdisc add dev $DUMMY handle 1: root prio`, then runs verify commands and finally 5 teardown commands. Expected exit codes represented here are `0, 1, 2, 255` and verification uses matchPattern matching.

## Dependencies
Depends on the tc-testing driver, configured `tc`/`ip` binaries, kernel qdisc support for this scheduler, and network namespace or device setup supplied by required plugins. Cases using multi-queue or scapy-style traffic additionally depend on the plugin-created device topology and packet generator support declared in the case metadata.

## Integration Points
Integrated through `tdc.py -f sources/linux/tools/testing/selftests/tc-testing/tc-tests/qdiscs/prio.json` or through directory discovery under `tc-tests`. The categories `prio, qdisc` allow targeted `-c` selection, while the IDs support exact `-e` runs. Results are aggregated by `TdcResults` into TAP or xUnit output.

## Risks
Regex expectations encode current `tc` text formatting, so harmless output wording or unit-format changes can break tests. Device capability assumptions, module availability, and namespace cleanup are common failure points; negative cases intentionally expect nonzero exits and must not be treated as infrastructure failures.

## Test/Build Signals
Build signal is JSON parse success and unique IDs. Runtime signal is TDC reporting each listed case as pass when command exit codes match and verification finds the expected prio qdisc/class/stat output. Useful smoke command: `./tdc.py -f sources/linux/tools/testing/selftests/tc-testing/tc-tests/qdiscs/prio.json` from the tc-testing directory with required privileges.
