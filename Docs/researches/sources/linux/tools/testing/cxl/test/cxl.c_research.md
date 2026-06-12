# Research: sources/linux/tools/testing/cxl/test/cxl.c

## Purpose

`test/cxl.c` is the main cxl_test topology and emulation module. It creates mock ACPI/CXL host bridges, ports, switches, memory devices, decoders, resources, and CEDT data so production CXL driver code can be tested without real CXL hardware.

## Important APIs/Data Structures

Module parameters `interleave_arithmetic`, `extended_linear_cache`, and `fail_autoassemble` shape the mock topology and decoder behavior. Platform-device arrays model multi-host, single-host, and restricted-CXL-host topologies plus memory devices. Mock ACPI tables include CFMWS windows and CXIMS data. `decoder_registry` tracks saved/restored decoder state. `struct cxl_mock_ops cxl_mock_ops` supplies callbacks for wrapped ACPI, PCI, CXL decoder, CDAT, resource, HMAT, and hmem operations.

## Control Flow

Module init populates mock CEDT windows/resources, registers mock ops, creates platform devices for host bridges, ports, switches, endpoints, and memory devices, and sets up decoder behavior. Wrapped production-driver calls enter through `cxl_mock_ops`, where mock ACPI parsing, PCI root lookup, HDM decoder setup, dport creation, CDAT parsing, resource walking, and region-intersection checks are answered from the synthetic topology. Module exit unregisters devices, frees decoder registry state, releases resources, and unregisters mock ops.

## Dependencies

The module depends on CXL core/driver headers, ACPI, PCI, platform devices, xarray, gen_pool resources, DAX/hmem integration, and `mock.h`. It also depends on wrapped symbols configured by the parent Kbuild.

## Integration Points

It is the central provider consumed by `mock.c` wrappers and by mocked CXL driver modules. `mem.c` supplies mock memory endpoints that this topology registers. `hmem_test.c` optionally registers a dax_hmem platform device. CXL namespace imports expose and consume CXL core helpers.

## Risks

The synthetic topology is large and closely tracks production CXL internals, so upstream API changes can break subtle assumptions. Decoder registry preservation/reset behavior is stateful and can hide bugs if not cleared correctly. Resource allocation and CEDT window construction must avoid overlapping or impossible ranges. Module parameters can create intentionally failing topologies, so tests must know which mode is active.

## Test/Build Signals

Build/link success verifies wrapper and CXL API compatibility. Runtime signals include platform-device registration, mock CEDT parsing, decoder commit/reset activity, and successful CXL driver probing. The `decoder_reset_preserve_registry` sysfs attribute and module parameters help exercise specific paths.
