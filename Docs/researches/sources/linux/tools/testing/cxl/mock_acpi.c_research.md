# Research: sources/linux/tools/testing/cxl/mock_acpi.c

## Purpose

`mock_acpi.c` overrides CXL host-bridge discovery so cxl_test can route ACPI lookups to mock bridge devices while preserving the normal ACPI path for non-mock devices.

## Important APIs/Data Structures

`to_cxl_host_bridge(struct device *host, struct device *dev)` returns the ACPI companion for mock bridges or a real ACPI0016 host bridge for real PCI roots. `get_cxl_mock_ops()` and `put_cxl_mock_ops()` acquire/release the active mock operation table. It uses ACPI helpers such as `ACPI_COMPANION()`, `to_acpi_device()`, `acpi_pci_find_root()`, and `acpi_device_hid()`.

## Control Flow

The function checks registered mock ops first. If the device is a mock bridge, it returns the device's ACPI companion. Platform devices are otherwise ignored. For real ACPI devices, it verifies a PCI root exists and that the HID is `ACPI0016`, then returns that bridge. The SRCU mock-ops reference is released on all exits.

## Dependencies

It depends on Linux platform device, device, ACPI, CXL headers, and `test/mock.h` for mock operation registration.

## Integration Points

Top-level CXL Kbuild links this object into the mocked `cxl_acpi` module. It bridges production CXL ACPI code to the cxl_test mock topology.

## Risks

The mock path depends on `ops->is_mock_bridge` being valid while protected by the mock ops SRCU reference. Real-device fallback is narrowly HID-based. Missing `put_cxl_mock_ops()` would leak SRCU read-side state, but this function handles the common exit path.

## Test/Build Signals

Build success validates access to mock and ACPI declarations. Runtime `dev_dbg()` output for found host bridges and successful mock topology enumeration indicate correct behavior.
