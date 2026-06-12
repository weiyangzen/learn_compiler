# Research: sources/linux/drivers/acpi/x86/apple.c

## Purpose
This file converts Apple-specific ACPI `_DSM` property payloads into a standard `_DSD`-like property package and attaches the result to the ACPI device's primary firmware node. It exists to normalize Apple firmware data into the generic property infrastructure expected by Linux drivers.

## Important APIs/Data Structures
- `acpi_extract_apple_properties(struct acpi_device *adev)` is the only externally visible function in the file.
- `apple_prp_guid` identifies the Apple `_DSM` property protocol.
- The code works with raw `union acpi_object` packages and buffers, plus a temporary bitmap of valid property tuples.
- Resulting data is attached through `adev->data.pointer` and `acpi_data_add_props(&adev->data, &apple_prp_guid, newprops)`.

## Control Flow
The function exits immediately unless `x86_apple_machine` is true. It then:
1. Evaluates `_DSM` function 0 as a buffer to check protocol version.
2. Requires non-empty data with first byte `3`.
3. Evaluates `_DSM` function 1 as a package of alternating key/value objects.
4. Filters out invalid entries, accepting only string keys and integer/buffer/string values.
5. Computes the exact allocation size for a transformed package-of-packages layout.
6. Copies keys and values into a freshly allocated ACPI object buffer laid out as `_DSD`-style tuples.
7. Stores and publishes the generated property package on the ACPI device.

## Dependencies
- ACPI `_DSM` evaluation helpers.
- Generic firmware property attachment helpers.
- Apple machine detection from x86 platform data.
- Bitmap helpers for tracking valid property pairs.

## Integration Points
- Drivers reading device properties through firmware node APIs can consume these converted Apple properties transparently after extraction.
- The function mutates `adev->data`, so it participates in ACPI device initialization ordering rather than being a standalone helper.

## Risks
- The translation assumes Apple’s versioned protocol and only supports version `3`.
- It silently skips malformed property pairs rather than failing the whole conversion.
- Memory layout is manually constructed; correctness depends on the size accounting and pointer arithmetic staying in sync.

## Test/Build Signals
- Runtime success is visible when Apple devices expose expected properties through the fwnode/property APIs.
- Informational logging occurs for unsupported protocol versions and skipped malformed properties, which are useful boot-time diagnostics.
