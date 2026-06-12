# Research: sources/linux/drivers/net/fddi/skfp/h/smt_p.h

## Purpose
This header enumerates SMT attribute/parameter IDs used by the SKFP SMT implementation. It is a generated constants file that lets frame parsers and builders refer to MIB/SMT parameters by symbolic names.

## Important APIs/Data Structures
The file defines many `SMT_Pxxxx` constants across station, MAC, path, port, private, ESS, and optional SBA ranges. ESS-relevant constants include `SMT_P0012`, `SMT_P0015` through `SMT_P001D`, and `SMT_P320B`, `SMT_P320F`, and `SMT_P3210` used by RAF allocation handling. Optional `ESS` and `SBA` sections add feature-specific private parameter IDs.

## Control Flow
There is no runtime flow. Code passes these IDs to helpers such as `sm_to_para()`, `smt_check_para()`, `smt_add_para()`, and MIB set/get routines to locate or construct typed SMT parameters.

## Dependencies
This is a constants-only header. Feature macros `ESS` and `SBA` control whether some IDs are defined.

## Integration Points
`ess.c` uses parameter ID arrays to validate RAF allocation response and change request frames, and uses individual IDs to extract resource type, command, path index, allocation address, category, payload, and overhead parameters. Broader SMT/PMF code uses the same IDs for MIB parameter management and status reporting.

## Risks
The generated numbers are protocol contracts; changing a value breaks frame parsing and management operations. Feature guards can cause compile errors if a module references a guarded ID without enabling the matching feature. Because the file contains many visually similar constants, manual edits are error-prone.

## Test/Build Signals
Build with ESS enabled to validate RAF parameter references and with SBA if allocator code is available. Runtime tests should verify `smt_check_para()` accepts expected parameter lists, rejects malformed RAF frames, and maps MIB parameter IDs to the intended fields.
