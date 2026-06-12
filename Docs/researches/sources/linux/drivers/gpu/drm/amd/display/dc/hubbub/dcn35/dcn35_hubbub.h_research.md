# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubbub/dcn35/dcn35_hubbub.h

## Purpose
This header defines DCN3.5 Hubbub register and mask/shift coverage and declares the DCN35 Hubbub APIs. It extends the DCN32 interface with host VM, Z8 watermark, QoS, COMPBUF config error, and fine-grain clock-gating fields.

## Important APIs/Data Structures
- `HUBBUB_REG_LIST_DCN35(id)` enumerates urgency, watermark-change, DRAM-state, global timer, VM, watermark, DET/COMPBUF, USR, UCLK/FCLK pstate, fault, request-rate, clock, SDPIF, memory power, host VM, DCHVM, Z8 watermark, and QoS-force registers.
- `HUBBUB_MASK_SH_LIST_DCN35(mask_sh)` extends DCN32 masks with HVM/RIOMMU fields, COMPBUF `CONFIG_ERROR`, fine-grain clock-gating repeat disable, Z8 watermarks, cstate deepsleep legacy mode, host VM QoS commit threshold, and minimum outstanding commit threshold.
- Declares constructor, watermark readback, refclk readout, watermark programming/init, COMPBUF and CRB helpers, initialization, and DCHVM initialization.

## Control Flow
No executable flow is present. The macros define register metadata consumed by resource setup, and the prototypes connect `dcn35_hubbub.c` implementations to other display construction code.

## Dependencies
- Includes `dcn32/dcn32_hubbub.h`, so DCN35 inherits the DCN32 API surface and mask-list baseline.
- Depends on generated register symbols and common register-helper macro conventions.

## Integration Points
- The register list supports `hubbub35_funcs` callbacks for watermark programming, host VM initialization, fine-grain clock gating, and readback.
- DCHVM fields integrate with `dcn35_dchvm_init`.
- QoS and outstanding-threshold fields integrate with DCN35 arbiter watermark programming.

## Risks
- The register list contains repeated entries for some COMPBUF/debug/clock registers; this may reflect inherited table patterns but should be treated carefully during edits.
- Fields added here must match hardware generation support; reusing the list for a non-DCN35 variant could misprogram registers.
- Missing Z8 or QoS fields would break DCN35-specific watermark programming.

## Test/Build Signals
- Compile-time expansion catches missing register symbols or shift/mask members.
- Runtime validation should exercise DCHVM init, Z8 watermark programming/readback, QoS threshold programming, fine-grain clock-gating control, and COMPBUF config-error checks.
