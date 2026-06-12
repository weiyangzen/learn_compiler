# Research: sources/linux/drivers/firewire/uapi-test.c

## Purpose

This file is a KUnit ABI layout test for FireWire character-device UAPI event structures. It protects user-visible structure sizes and member offsets, including architecture-specific alignment for an older response event.

## Important APIs/Data Structures

- `struct fw_cdev_event_response`, `struct fw_cdev_event_request3`, `struct fw_cdev_event_response2`, and `struct fw_cdev_event_phy_packet2` are the UAPI layouts under test.
- `offsetof()` and `sizeof()` checks encode the ABI contract.
- `structure_layout_test_cases` and `structure_layout_test_suite` register the suite named `firewire-uapi-structure-layout`.
- `CONFIG_X86_32` selects the known 32-bit alignment variant for `fw_cdev_event_response`.

## Control Flow

- `structure_layout_event_response()` checks the legacy response size and offsets, with a 20-byte size on x86-32 and 24 bytes otherwise.
- `structure_layout_event_request3()` checks the v6.5 request3 event size and all fields through the flexible `data` offset.
- `structure_layout_event_response2()` checks the v6.5 response2 event including request and response timestamps.
- `structure_layout_event_phy_packet2()` checks the v6.5 PHY packet event including timestamp and payload offset.
- `kunit_test_suite()` registers all four layout tests.

## Dependencies

- Depends on `<kunit/test.h>` for KUnit assertions and module test registration.
- Depends on `<linux/firewire-cdev.h>` for the UAPI structure definitions.
- Depends on compiler and architecture layout rules, especially aggregate alignment for 64-bit fields.

## Integration Points

- Integrates with FireWire userspace ABI maintenance: failures indicate a potential break in `firewire-cdev` consumers.
- Complements source-level UAPI review by making layout changes visible in automated test output.
- Useful for architecture coverage because x86-32 has an explicitly documented exception.

## Risks

- Layout assertions are exact, so intentional ABI additions would require careful UAPI compatibility review and test updates.
- The test checks selected structures only; other FireWire UAPI structs can still regress without this suite noticing.
- Architecture conditionals cover `CONFIG_X86_32` specifically, so other unusual ABI alignments would need additional expectations if supported.

## Test/Build Signals

- Build signal: the suite compiles when KUnit and FireWire cdev UAPI headers are available.
- Test signal: `firewire-uapi-structure-layout` passes all four cases on the target architecture.
- Failure signal: any size or offset mismatch is a user ABI compatibility warning, not just an internal refactor issue.
