# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/qdiscs/htb.json

## Purpose
TDC declarative test catalog for Hierarchical Token Bucket qdisc creation, root attributes, class parameters, and deletion semantics. It contains 12 cases in categories `htb, qdisc` with IDs `0904, 3906, 8492, 9502, b924, 4359, 9048, 4994, 9523, 5353, 346a, 303a`.

## Important APIs/Data Structures
Each array element is a TDC case dictionary with fields such as `id`, `name`, `category`, `plugins.requires`, `setup`, `cmdUnderTest`, `expExitCode`, `verifyCmd`, `matchPattern` or `matchJSON`, `matchCount`, and `teardown`. The file relies on TDC template names such as `$TC`, `$DUMMY`, `$ETH`, `$DEV1`, and namespace-provided devices. Plugin requirements: `nsPlugin`.

## Control Flow
`tdc.py` loads the JSON, expands command templates, runs 8 setup commands across the file before selected case commands, executes representative commands including `$TC qdisc add dev $DUMMY handle 1: root htb`, then runs verify commands and finally 11 teardown commands. Expected exit codes represented here are `0` and verification uses matchPattern matching.

## Dependencies
Depends on the tc-testing driver, configured `tc`/`ip` binaries, kernel qdisc support for this scheduler, and network namespace or device setup supplied by required plugins. Cases using multi-queue or scapy-style traffic additionally depend on the plugin-created device topology and packet generator support declared in the case metadata.

## Integration Points
Integrated through `tdc.py -f sources/linux/tools/testing/selftests/tc-testing/tc-tests/qdiscs/htb.json` or through directory discovery under `tc-tests`. The categories `htb, qdisc` allow targeted `-c` selection, while the IDs support exact `-e` runs. Results are aggregated by `TdcResults` into TAP or xUnit output.

## Risks
Regex expectations encode current `tc` text formatting, so harmless output wording or unit-format changes can break tests. Device capability assumptions, module availability, and namespace cleanup are common failure points; negative cases intentionally expect nonzero exits and must not be treated as infrastructure failures.

## Test/Build Signals
Build signal is JSON parse success and unique IDs. Runtime signal is TDC reporting each listed case as pass when command exit codes match and verification finds the expected htb qdisc/class/stat output. Useful smoke command: `./tdc.py -f sources/linux/tools/testing/selftests/tc-testing/tc-tests/qdiscs/htb.json` from the tc-testing directory with required privileges.
