# Research: sources/llvm-project/lld/test/ELF/compressed-input-err.s

## Purpose
Validates generic compressed-input error handling for too-short headers, unsupported compression types, and zlib data corruption.

## Important APIs/Data Structures
Uses three YAML documents defining malformed ELF64 `.debug_info` sections with `SHF_COMPRESSED`: short header, compression type 3, and invalid zlib payload.

## Control Flow
Each YAML document is converted with `yaml2obj` and linked. The first two must fail with corruption/unsupported-type errors; the third fails normally but is allowed with `--noinhibit-exec` in shared mode.

## Dependencies
Requires zlib plus `yaml2obj`, `ld.lld`, and `FileCheck`.

## Integration Points
Covers low-level compressed section validation before debug data is consumed and `--noinhibit-exec` behavior for recoverable decompression errors.

## Risks
Malformed compressed headers can trigger bounds bugs; unsupported types need deterministic errors rather than backend-dependent behavior.

## Test/Build Signals
Expected errors are `corrupted compressed section`, `unsupported compression type (3)`, and `decompress failed: zlib error: Z_DATA_ERROR`; the `--noinhibit-exec` shared link succeeds.
