# Research: sources/linux/include/uapi/linux/vmcore.h

## Purpose
Defines UAPI records used in vmcore crash dump notes, especially device dump headers and hardware error type identifiers.

## Important APIs/data structures
Exports `VMCOREDD_NOTE_NAME`, `VMCOREDD_MAX_NAME_BYTES`, `struct vmcoredd_header`, and `enum hwerr_error_type`.

## Control flow
During crash dump capture, producers write typed note headers with name, size, and dump metadata; readers parse the vmcore notes and interpret hardware error type values.

## Dependencies
Includes `linux/types.h`.

## Integration points
Used by kdump/vmcore tooling, crash analysis utilities, and device drivers that contribute device dump data to crash notes.

## Risks
Name-size limits and note header layout are ABI-visible. Incorrect dump sizes can make crash tools skip or misparse device data.

## Test/build signals
Signals include vmcore generation with device dump notes, crash utility parsing, and compile checks for user-space dump readers.
