# Research: sources/linux/samples/rpmsg/rpmsg_client_sample.c

## Purpose
Show a minimal RPMsg client driver that sends `"hello world!"` to a remote endpoint and echoes further messages until a configurable count is reached.

## Important APIs/Data Structures
Uses `struct rpmsg_driver`, `struct rpmsg_device_id`, `module_rpmsg_driver`, `rpmsg_send`, and `devm_kzalloc`. `struct instance_data` stores `rx_count`; module parameter `count` controls sample lifetime.

## Control Flow
Probe logs channel endpoints, allocates instance data, attaches it to the device, and sends the first message. The callback logs each inbound message, prints a hex dump, stops sending after `rx_count >= count`, otherwise sends another message through `rpdev->ept`. Remove only logs teardown.

## Dependencies
Requires RPMsg core and a remote endpoint advertising `rpmsg-client-sample`.

## Integration Points
Integrates with RPMsg device matching, endpoint callbacks, and remote processor messaging transports.

## Risks
The callback assumes driver data exists and does not validate remote payload semantics. With high `count`, it can generate a long ping-pong loop.

## Test/Build Signals
Builds under `CONFIG_SAMPLE_RPMSG_CLIENT`; runtime success appears as `new channel`, `incoming msg`, and eventual `goodbye!` logs.
