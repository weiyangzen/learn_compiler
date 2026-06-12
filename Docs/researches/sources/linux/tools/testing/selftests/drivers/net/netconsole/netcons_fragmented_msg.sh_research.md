# Research: sources/linux/tools/testing/selftests/drivers/net/netconsole/netcons_fragmented_msg.sh

## Purpose
This test verifies netconsole fragmentation for messages and userdata that exceed a packet's maximum payload. It checks that fragments can be reassembled by removing headers and preserving message and userdata content.

## Important APIs/Data Structures
It uses long `USERDATA_VALUE` and generated `MSG` strings. Local helpers `header_to_regex`, `extract_msg`, and `validate_fragmented_result` strip `ncfrag` headers and compare received payload content.

## Control Flow
The script loads modules, creates a dynamic target, sets userdata, sends one long message with release appended, validates reassembled content, disables release append, sends a smaller fragmented message, and validates again.

## Dependencies
It depends on `lib_netcons.sh`, dynamic netconsole, netdevsim, namespaces, socat, sed/grep, and fragmented-message support in netconsole.

## Integration Points
The test exercises netconsole output formatting, fragmentation headers, userdata handling, and optional release sysdata in the packet stream.

## Risks
The header stripping logic assumes a specific `ncfrag=offset/total;` format. Output file reuse between tests can be risky if previous capture content is not overwritten as expected.

## Test/Build Signals
Signals are successful output capture and `validate_fragmented_result` finding both original message text and long userdata after header removal.
