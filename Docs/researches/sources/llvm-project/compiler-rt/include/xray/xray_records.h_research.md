# Research: sources/llvm-project/compiler-rt/include/xray/xray_records.h

## Purpose

`xray_records.h` exposes fixed-layout C++ record types used by XRay in-memory and file logging implementations.

## Important APIs/Data Structures

The file defines `__xray::FileTypes`, `FdrAdditionalHeaderData`, `XRayFileHeader`, `RecordTypes`, `XRayRecord`, and `XRayArgPayload`. Static assertions enforce 16-byte FDR extra data and 32-byte file header, normal record, and argument payload sizes.

## Control Flow

Logging code fills an `XRayFileHeader` to describe the file version, log type, TSC flags, cycle frequency, and extra timestamp/FDR/free-form data. Event streams then contain `XRayRecord` entries for normal function events or `XRayArgPayload` records for first-argument payloads.

## Dependencies

The header depends on `<cstdint>` and on the platform definition of `timespec`, which appears in a union field of `XRayFileHeader`.

## Integration Points

XRay logging implementations and readers use these layouts as the binary contract for log buffers and files. `NAIVE_LOG` and `FDR_LOG` distinguish mode-specific interpretation.

## Risks

The structs are packed and size-constrained, so field changes are ABI/file-format changes. CPU is limited to an 8-bit field. Readers must respect the `RecordType` discriminant before interpreting a 32-byte record body.

## Test/Build Signals

Build signals include static assertion success on supported targets. Runtime/file-format signals include readers accepting the 32-byte header and records, correct type discrimination between normal and argument records, and correct FDR thread-buffer-size interpretation.
