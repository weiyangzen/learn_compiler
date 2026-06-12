# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/t4fw_version.h

## Purpose

`t4fw_version.h` centralizes the expected and minimum firmware version constants for Chelsio T4, T5, and T6 adapters. It is a small compatibility contract between host driver code and firmware images.

## Important APIs/Data Structures

- T4 expected firmware version macros: `T4FW_VERSION_MAJOR`, `T4FW_VERSION_MINOR`, `T4FW_VERSION_MICRO`, and `T4FW_VERSION_BUILD`, set to `1.23.3.0` in hexadecimal byte form.
- T4 minimum supported firmware macros: `T4FW_MIN_VERSION_MAJOR`, `T4FW_MIN_VERSION_MINOR`, and `T4FW_MIN_VERSION_MICRO`, set to `1.4.0`.
- T5 expected firmware version macros: `T5FW_VERSION_MAJOR`, `T5FW_VERSION_MINOR`, `T5FW_VERSION_MICRO`, and `T5FW_VERSION_BUILD`, also `1.23.3.0`.
- T5 minimum supported firmware macros: `T5FW_MIN_VERSION_MAJOR`, `T5FW_MIN_VERSION_MINOR`, and `T5FW_MIN_VERSION_MICRO`, all zero in this file.
- T6 expected firmware version macros: `T6FW_VERSION_MAJOR`, `T6FW_VERSION_MINOR`, `T6FW_VERSION_MICRO`, and `T6FW_VERSION_BUILD`, also `1.23.3.0`.
- T6 minimum supported firmware macros: `T6FW_MIN_VERSION_MAJOR`, `T6FW_MIN_VERSION_MINOR`, and `T6FW_MIN_VERSION_MICRO`, all zero in this file.

## Control Flow

This header has no executable control flow. Consumers include it and compare firmware revision fields against the expected or minimum version constants. The intended flow is:

1. Driver reads firmware revision from device/firmware metadata.
2. Driver extracts major/minor/micro/build bytes.
3. Driver compares those values with the chip-family-specific constants in this header.
4. Driver accepts, warns, or rejects firmware based on compatibility policy implemented by the caller.

## Dependencies

The file is self-contained apart from normal C preprocessor support and its include guard. It does not include other headers and declares no types. Within this work item, firmware revision display in `cxgb4vf_main.c` uses `FW_HDR_FW_VER_*` extraction macros from `t4fw_api.h`, while version policy constants live here for other Chelsio driver code.

## Integration Points

- Firmware loading/version-check logic can use these constants to decide whether the running firmware is recommended or minimally acceptable.
- Driver diagnostics can combine these constants with `struct fw_hdr` version fields from `t4fw_api.h`.
- Build integration is simple: this header is expected to be included by Chelsio driver sources which need firmware compatibility constants.

## Risks

- Stale version constants can cause false warnings or missed incompatibilities when firmware ABI requirements change.
- T5/T6 minimum versions are zeroed here, so any stricter policy must be enforced elsewhere.
- The constants are split by chip family; using T4 constants for T5/T6 or vice versa would report incorrect compatibility.
- The values are byte constants, not formatted strings, so consumers must format/compare them carefully.

## Test/Build Signals

- Compilation of consumers verifies macro names and include-guard behavior.
- Runtime signals are firmware-version messages, driver warnings, and successful adapter initialization when firmware revisions are checked.
- A useful targeted check is to confirm any displayed firmware revision matches the bytes extracted from firmware headers or device parameters.
