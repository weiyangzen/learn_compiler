# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_ta_if.h

## Purpose
`ras_ta_if.h` defines the host-to-RAS-TA command ABI. It enumerates TA commands, statuses, RAS blocks, error types, address query modes, NPS modes, and shared input/output command buffer layouts.

## Important APIs/Data Structures
Important definitions include `RAS_TA_HOST_IF_VER`, `RSP_ID_MASK`, `RSP_ID()`, command ids (`ENABLE_FEATURES`, `DISABLE_FEATURES`, `TRIGGER_ERROR`, `QUERY_ADDRESS`), `enum ras_ta_status`, `enum ras_ta_block`, `enum ras_ta_error_type`, `struct ras_ta_trigger_error_input`, `ras_ta_init_flags`, MCA/physical address structs, query input/output structs, `union ras_ta_cmd_input`, `union ras_ta_cmd_output`, and `struct ras_ta_cmd`.

## Control Flow
The header has no execution flow, but it controls PSP runtime command layout. `ras_psp.c` writes `cmd_id`, fills `ras_in_message`, sends PSP invoke commands, checks `ras_status` and `if_version`, and reads `ras_out_message`.

## Dependencies
It includes `ras.h` for common integer/kernel types and broader RAS context definitions.

## Integration Points
`ras_psp.c` uses this ABI for TA load initialization, error injection, and address query. `ras_umc.c` and `ras_umc_v12_0.c` use TA address query types when PSP-supported translation is available.

## Risks
This is firmware ABI surface: enum values, union sizes, and field ordering must remain stable. `RAS_TA_HOST_IF_VER` is checked at runtime; increasing TA interface versions without host support causes command failure.

## Test/Build Signals
Build should validate all command structures fit within `union ras_ta_cmd_input/output`. Tests should cover status interpretation, unsupported interface version, query address payloads, and trigger-error payload encoding.
