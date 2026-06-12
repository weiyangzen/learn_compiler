# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/qdiscs/qfq.json

## Purpose
TDC declarative test catalog for QFQ qdisc and class attributes including weight, maxpkt, multiple classes, MTU/STAB edge cases, and packet-drop behavior. It contains 12 cases in categories `qdisc, qfq, scapy` with IDs `0582, c9a3, d364, 8452, 22df, 92ee, d920, 0548, 5901, 85ee, ddfa, 5993`.

## Important APIs/Data Structures
Each array element is a TDC case dictionary with fields such as `id`, `name`, `category`, `plugins.requires`, `setup`, `cmdUnderTest`, `expExitCode`, `verifyCmd`, `matchPattern` or `matchJSON`, `matchCount`, and `teardown`. The file relies on TDC template names such as `$TC`, `$DUMMY`, `$ETH`, `$DEV1`, and namespace-provided devices. Plugin requirements: `nsPlugin, scapyPlugin`.

## Control Flow
`tdc.py` loads the JSON, expands command templates, runs 18 setup commands across the file before selected case commands, executes representative commands including `$TC qdisc add dev $DUMMY handle 1: root qfq`, then runs verify commands and finally 9 teardown commands. Expected exit codes represented here are `0, 2` and verification uses matchPattern matching.

## Dependencies
Depends on the tc-testing driver, configured `tc`/`ip` binaries, kernel qdisc support for this scheduler, and network namespace or device setup supplied by required plugins. Cases using multi-queue or scapy-style traffic additionally depend on the plugin-created device topology and packet generator support declared in the case metadata.

## Integration Points
Integrated through `tdc.py -f sources/linux/tools/testing/selftests/tc-testing/tc-tests/qdiscs/qfq.json` or through directory discovery under `tc-tests`. The categories `qdisc, qfq, scapy` allow targeted `-c` selection, while the IDs support exact `-e` runs. Results are aggregated by `TdcResults` into TAP or xUnit output.

## Risks
Regex expectations encode current `tc` text formatting, so harmless output wording or unit-format changes can break tests. Device capability assumptions, module availability, and namespace cleanup are common failure points; negative cases intentionally expect nonzero exits and must not be treated as infrastructure failures.

## Test/Build Signals
Build signal is JSON parse success and unique IDs. Runtime signal is TDC reporting each listed case as pass when command exit codes match and verification finds the expected qfq qdisc/class/stat output. Useful smoke command: `./tdc.py -f sources/linux/tools/testing/selftests/tc-testing/tc-tests/qdiscs/qfq.json` from the tc-testing directory with required privileges.
