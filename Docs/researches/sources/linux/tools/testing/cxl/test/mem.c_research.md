# Research: sources/linux/tools/testing/cxl/test/mem.c

## Purpose

`test/mem.c` implements mock CXL memory devices and mailbox behavior for cxl_test. It emulates identify, logs, health, events, security, poison, firmware update, labels, features, and mailbox command dispatch for synthetic CXL endpoints.

## Important APIs/Data Structures

Constants define label storage, firmware slots, device size, poison limits, and event-log limits. `mock_cel` describes supported mailbox command effects. `struct mock_event_log`, `struct mock_event_store`, and predefined records model event delivery and clearing. `struct cxl_mockmem_data` holds mock device state including security, LSA, firmware, events, poison, and feature data. `cxl_mock_mbox_send()` dispatches CXL mailbox commands. `cxl_mock_mem_probe()` creates mock state and registers attributes.

## Control Flow

Probe allocates mock state, label and firmware buffers, initializes event and feature data, creates a mailbox, and registers a CXL memdev-like endpoint. Mailbox commands enter `cxl_mock_mbox_send()`, which validates payload sizes and routes opcodes to handlers for logs, identity, partitions, security, LSA, health, poison, firmware, and features. Event trigger sysfs adds mock events and wakes notification paths. Sanitize and security commands update state and may schedule delayed work. Remove/exit paths clean up platform driver state and allocated resources.

## Dependencies

The module depends on CXL mailbox/core headers, platform driver APIs, workqueues, sysfs attributes, UUID/guid helpers, and namespace imports from the mocked CXL core. It is built as `cxl_mock_mem` by `test/Kbuild`.

## Integration Points

`cxl.c` registers platform devices that bind to this mock memory driver. Production CXL mem/core code exercises this mock through standard mailbox interfaces. Tests can manipulate sysfs attributes to trigger events, poison injection, firmware state, and security transitions.

## Risks

The file intentionally mirrors many CXL mailbox semantics, so command payload layout drift is a maintenance risk. Security and sanitize state machines are easy to get subtly wrong. Poison injection uses global limits and lists that must stay consistent across devices. Large emulated LSA/firmware buffers consume memory, and sysfs-triggered paths must remain synchronized with mailbox state.

## Test/Build Signals

Build/link success validates mailbox API compatibility. Runtime success includes successful mock memory probe, mailbox command responses, event notification behavior, sysfs attribute operation, and clean driver removal. Failed command validation should return CXL mailbox error statuses rather than crashing.
