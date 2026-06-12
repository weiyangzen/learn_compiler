# Research: sources/linux/drivers/firmware/efi/stmm/mm_communication.h

## Purpose
Defines the wire-format contract used by the TEE StandaloneMM EFI variable driver. The header mirrors EDK2 Management Mode variable protocol structures so Linux can build OP-TEE shared-memory messages that StandaloneMM understands.

## Important APIs/data structures
Key constants include `PTA_STMM_UUID`, `PTA_STMM_CMD_COMMUNICATE`, `EFI_MM_VARIABLE_GUID`, SPM return codes, and `SMM_VARIABLE_FUNCTION_*` selectors. Important layouts are `efi_mm_communicate_header`, `smm_variable_communicate_header`, `smm_variable_access`, `smm_variable_getnext`, `smm_variable_query_info`, `var_check_property`, and `smm_variable_var_check_property`.

## Control flow
This file has no executable flow; it constrains how callers compose a nested message: MM communicate header, variable communicate header, then function-specific payload.

## Dependencies
Depends on EFI GUID/types and Linux bit macros via includers. The `__packed` layout is part of the ABI with firmware.

## Integration points
Consumed by `tee_stmm_efi.c` to implement EFI variable get, set, enumerate, property, payload-size, and query-info operations.

## Risks
Any layout, size, GUID, or function-number mismatch breaks firmware communication. Flexible array sizes require callers to validate payload bounds before allocation and copy.

## Test/build signals
Build coverage comes through the TEE STMM EFI variable driver. Useful tests exercise variable reads/writes and `GetNextVariableName` through OP-TEE StandaloneMM.
