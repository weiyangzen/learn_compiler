# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubbub/dcn42/dcn42_hubbub.h

## Purpose
This header defines DCN4.2 Hubbub constants, register lists, mask/shift fields, and the DCN42 constructor prototype. It describes a DCN4.2 register surface with four watermark sets, DCHVM support, Z8 watermarks, QoS controls, timeout/status fields, and DCN42-specific DRAM-state controls.

## Important APIs/Data Structures
- Constants: `DCN42_CRB_SIZE_KB` is 1792, `DCN42_DEFAULT_DET_SIZE` is 320, and `DCN42_CRB_SEGMENT_SIZE_KB` is 64.
- `HUBBUB_REG_LIST_DCN42(id)` enumerates urgency, watermark change, DRAM state, global timer, VM, SR enter/exit, fractional urgency, trip-to-memory, DET/COMPBUF, USR, UCLK/FCLK pstate, fault, request-rate, clock, SDPIF, memory power, host VM, DCHVM, Z8 watermark, and QoS registers.
- `HUBBUB_MASK_SH_LIST_DCN4_2(mask_sh)` extends DCN32 masks with DCHVM, COMPBUF, fine-grain clock gating, arbiter outstanding controls, four-set DCN4x watermark fields, DCFCLK deep sleep force fields, QoS thresholds, VM/fault fields, timeout detection, ROB overflow, urgent zero-size request enable, and cstate swath check fields.
- Declares `hubbub42_construct(...)`.

## Control Flow
The header has no executable control flow. Register and mask macros are expanded by resource construction, and the constructor prototype links to `dcn42_hubbub.c`.

## Dependencies
- Includes `dcn32/dcn32_hubbub.h`, inheriting common Hubbub types and DCN32 helper declarations.
- Relies on generated ASIC register symbols and field names for all listed `SR` and `HUBBUB_SF` entries.

## Integration Points
- Supports the DCN42 function table in `dcn42_hubbub.c`, including DCHVM, CRB, four-set watermarks, request limits, and arbiter controls.
- The timeout and ROB status fields integrate with diagnostic or fault-handling paths that inspect Hubbub status.
- DCFCLK deep sleep force fields support DCN42-specific power control.

## Risks
- The mask list repeats some categories after extending DCN32, so edits must avoid accidental duplicate-field drift.
- DCN42 differs from DCN4.01 by using four DCN4x sets rather than only A/B; using the wrong list would omit C/D watermarks.
- Timeout, ROB, urgent-zero-size, and cstate debug fields are sensitive status/control fields that require careful validation.

## Test/Build Signals
- Compile-time register table generation is the first signal for missing or renamed fields.
- Runtime signals include four-set watermark programming, DCHVM initialization, request-rate programming, DCFCLK deep sleep force behavior, timeout/status reporting, and DET/COMPBUF segment operations.
