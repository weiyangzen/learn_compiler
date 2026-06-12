# Research: sources/linux/drivers/platform/chrome/wilco_ec/debugfs.c

## Purpose
This optional Wilco EC module creates debugfs controls for raw mailbox commands, H1 GPIO status, and synthetic test-event generation. It is intended for development and diagnostics rather than production use.

## Important APIs/Data Structures
`struct wilco_ec_debugfs` stores the EC pointer, debugfs root, response size, raw response bytes, and formatted hex buffer. The `raw` file uses `raw_write` and `raw_read`. `h1_gpio` and `test_event` use `DEFINE_DEBUGFS_ATTRIBUTE` around mailbox helper commands.

## Control Flow
Probe obtains the parent `wilco_ec_device`, allocates global debug state, creates `/sys/kernel/debug/wilco_ec`, and adds `raw`, `h1_gpio`, and `test_event` files. Raw writes parse whitespace-separated hex bytes; the first two bytes form the Wilco message type and the rest form request data. The command is sent through `wilco_ec_mailbox`, and the next raw read returns a single formatted hex dump of the response, then clears `response_size`.

## Dependencies
The file depends on debugfs, Wilco EC mailbox API, platform-device binding, hex parsing helpers, and `hex_dump_to_buffer`.

## Integration Points
The core Wilco driver creates the `wilco-ec-debugfs` child platform device. Debugfs operations share the core mailbox lock via `wilco_ec_mailbox`.

## Risks
`debug_info` is a global pointer, so multiple Wilco EC instances would collide. Raw command access can send arbitrary mailbox payloads and can affect hardware state. The raw read response is single-shot and not per-open, so concurrent users can race. Probe silently succeeds without debugfs state if allocation fails.

## Test/Build Signals
Build with `CONFIG_WILCO_EC_DEBUGFS`. Test valid and invalid hex parsing, short raw commands, mailbox failures, single-shot raw read behavior, H1 GPIO command response handling, test-event generation, debugfs removal, and behavior with concurrent debugfs accesses.
