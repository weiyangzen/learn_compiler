# Research: sources/linux/tools/testing/selftests/tc-testing/plugin-lib/scapyPlugin.py

## Purpose
`scapyPlugin.py` injects packets for tc-testing cases that include a `scapy` block. It lets JSON tests exercise packet-matching behavior after installing filters or actions.

## Important APIs/Data Structures
Class `SubPlugin(TdcPlugin)` implements `post_execute()`. It expects each scapy block to contain `iface`, `count`, and `packet`. It imports `scapy.all`, uses `Template` substitution for interface names, evaluates packet expressions with `eval()`, and sends packets with `sendp()`.

## Control Flow
After the command under test executes, the plugin checks `self.args.caseinfo` for `scapy`. It normalizes a single block to a list, validates required keys, evaluates the packet expression, substitutes interface names containing `$`, and sends the packet `count` times.

## Dependencies
It depends on Python scapy, tdc case metadata, configured `NAMES`, packet-capable interfaces, and privileges to send L2 frames.

## Integration Points
`scapy-example.json` demonstrates the expected schema. The plugin integrates at `post_execute`, so verification commands can observe packet counters updated by injected traffic.

## Risks
Using `eval()` on JSON-provided packet expressions is powerful but unsafe for untrusted test catalogs. Missing keys print diagnostics but do not stop execution before attempting later access. Packet delivery and tc counter updates can be timing-sensitive.

## Test/Build Signals
Import failure exits with installation guidance. Runtime pass is indirect: later `verifyCmd` and `matchPattern` must see counters matching sent packets.
