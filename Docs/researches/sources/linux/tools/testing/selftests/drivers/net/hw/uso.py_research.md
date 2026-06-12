# Research: sources/linux/tools/testing/selftests/drivers/net/hw/uso.py

## Purpose
This selftest validates UDP segmentation offload. It sends large UDP datagrams using the `UDP_SEGMENT` socket option and confirms that the peer receives the full payload and that the local NIC transmits at least the expected number of packet segments.

## Important APIs and Data Structures
The script hardcodes `UDP_SEGMENT = 103`, since Python does not expose it. Variants cover IPv4 and IPv6 with exact and partial final segment payload sizes. It reads TX packet counters through `ip -s link show` JSON.

## Control Flow
For each variant, `_test_uso()` requires the IP version and remote `socat`, enables `tx-udp-segmentation`, records TX packet count, starts a remote UDP listener, sends one segmented datagram, validates received byte count, waits for stats to settle, and checks the TX packet delta is at least the expected segment count.

## Dependencies
The test depends on UDP segmentation socket support, driver support for `tx-udp-segmentation`, remote `socat`, working IPv4/IPv6 connectivity, and accurate link TX packet counters.

## Integration Points
It exercises socket-level USO, ethtool feature control, the driver TX offload path, and observable peer delivery.

## Risks
The TX packet counter is not USO-specific, so unrelated TX traffic can only make the lower-bound assertion easier. The test does not verify that segmentation happened in hardware, only that the feature can be enabled and the resulting transmission has expected segment-level accounting and payload integrity.

## Test and Build Signals
Success requires exact received payload length and TX packet delta greater than or equal to computed segment count. Skips occur if the device cannot enable `tx-udp-segmentation`, lacks the requested IP version, or lacks remote `socat`.
