# Research: sources/linux/tools/testing/selftests/net/forwarding/tc_flower_cfm.sh

## Purpose
This selftest validates tc flower matching on CFM fields. It checks CFM opcode, level, and combined level/opcode matches.

## Important APIs/Data Structures
`ALL_TESTS` includes `match_cfm_opcode`, `match_cfm_level`, and `match_cfm_level_and_opcode`. Helpers `u8_to_hex` and `generate_cfm_hdr` construct CFM packet bytes. The topology uses two interfaces and H2 ingress clsact.

## Control Flow
Setup initializes H1/H2. Each CFM test installs flower filters for correct and incorrect CFM values, sends crafted CFM frames, verifies expected filter counters, and removes the filters. Results are logged through the common test framework.

## Dependencies
It sources `tc_common.sh` and `lib.sh`, and depends on `tc flower` CFM key support plus mausezahn/raw packet generation support.

## Integration Points
The file bridges raw CFM frame construction and flower's CFM parser. It provides targeted coverage for OAM frame classifier fields rather than ordinary IP traffic.

## Risks
CFM header encoding errors can invalidate the test more than the classifier. Kernel or iproute2 support for CFM flower keys may vary. Counter checks can be exact and timing-sensitive.

## Test/Build Signals
Signals are tc counter checks and `log_test` output for each CFM match. There is no build artifact.
