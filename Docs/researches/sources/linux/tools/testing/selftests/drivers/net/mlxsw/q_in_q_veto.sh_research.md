# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/q_in_q_veto.sh

## Purpose
Verifies that mlxsw rejects unsupported 802.1ad/Q-in-Q configurations and emits extack diagnostics.

## Important APIs and Data Structures
`ALL_TESTS` covers creating 802.1ad VLAN uppers on front-panel ports, bridge ports, LAGs, bridges, and 802.1ad bridges; adding IP addresses to 802.1ad bridges; enslaving devices with VLAN uppers; and switching bridge VLAN protocol. Shared helper `create_vlan_upper_on_top_of_bridge` parameterizes protocol combinations.

## Control Flow
Setup brings two ports up. Each test constructs a small bridge/LAG/VLAN scenario, attempts an unsupported operation expecting failure, often repeats it and greps stderr for `mlxsw_spectrum`, logs the test, then deletes created objects.

## Dependencies
Sources `lib.sh`; uses `ip link`, `bridge`, bond devices, bridge VLAN protocol options, extack stderr, and selftest `check_fail`/`check_err`.

## Integration Points
Exercises mlxsw switchdev veto paths for unsupported QinQ and provider-bridge configurations.

## Risks
The test relies on specific extack text and on unsupported configurations remaining unsupported. Some temporary LAG/bridge state shares `swp1`, so incomplete cleanup can cascade. One log message mentions switching protocol direction imprecisely relative to the command.

## Test/Build Signals
Passes when every invalid operation fails and expected extack text is present where checked. Requires two ports and bond/bridge support.
