# Research: sources/linux/tools/testing/cxl/test/mock.h

## Purpose

`test/mock.h` declares the cxl_test mock operation table and registration helpers shared by the mock topology, wrapper layer, and ACPI bridge code.

## Important APIs/Data Structures

`struct cxl_mock_ops` contains callbacks for mock ACPI identification, CEDT parsing, bridge/port/device tests, ACPI evaluation, PCI root lookup, decoder setup, CDAT parsing, dport creation, HMAT cache sizing, hmem walking, and resource intersection checks. `hmem_test_init()` and `hmem_test_exit()` expose optional hmem platform-device hooks. Registration helpers manage active mock ops under SRCU protection.

## Control Flow

The header has no executable logic. Implementers fill a `struct cxl_mock_ops`, register it with `register_cxl_mock_ops()`, and wrappers retrieve it with `get_cxl_mock_ops()`/`put_cxl_mock_ops()`.

## Dependencies

It depends on Linux list, ACPI, DAX, and CXL headers. Types such as `struct cxl_port`, `struct cxl_dport`, and `walk_hmem_fn` come from those headers.

## Integration Points

`cxl.c` defines the concrete operations, `mock.c` dispatches wrappers through them, and `mock_acpi.c` uses bridge-detection callbacks. The header is the central contract between those files.

## Risks

Adding a wrapped behavior requires updating this table and all users consistently. Callback signatures are tied to internal kernel APIs, so upstream changes can break the test suite. Null callback handling is mostly the responsibility of wrapper implementations.

## Test/Build Signals

Compile success across `cxl.c`, `mock.c`, and `mock_acpi.c` validates the table contract. Runtime behavior is validated by wrappers dispatching to the registered operations for mock devices.
