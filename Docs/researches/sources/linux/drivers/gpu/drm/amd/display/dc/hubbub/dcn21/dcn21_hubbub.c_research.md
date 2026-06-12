# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubbub/dcn21/dcn21_hubbub.c

## Purpose
Implements the DCN2.1 hubbub backend with host VM/rIOMMU initialization, VM-aware watermark fields, request throttling thresholds, and a DCN2.1-specific function table.

## Important APIs and Data Structures
- `dcn21_dchvm_init()` initializes the DCHVM block, polls rIOMMU active, sets power status, requests prefetch, enables clock gating, and records `riommu_active`.
- `hubbub21_init_dchub()` programs system aperture, initializes VMID 0, and optionally runs the rIOMMU prefetch workaround.
- `hubbub21_program_urgent_watermarks()`, `hubbub21_program_stutter_watermarks()`, and `hubbub21_program_pstate_watermarks()` program both normal and VM-row watermark fields.
- `hubbub21_program_watermarks()` applies arbitration/request/QOS thresholds.
- `hubbub21_apply_DEDCN21_147_wa()` rewrites watermark A as a workaround.

## Control Flow
DCHVM init requests host VM initialization, polls `RIOMMU_ACTIVE` with microsecond delays, then starts prefetch and waits for completion. DCHUB init programs aperture registers, configures VMID 0 with a page-table-base low-bit hack, and conditionally runs DCHVM init based on config. Watermark programming mirrors DCN1 safe-to-lower semantics while writing paired VM-row fields.

## Dependencies
The file depends on Linux delay helpers, Display Core services, DCN2 hubbub/VMID support, its DCN2.1 header, and register helpers. It reuses DCN1 self-refresh control and DCN2 DCC/VM helpers.

## Integration Points
DCN2.1 resource construction installs `hubbub21_funcs`. GPUVM setup, bandwidth programming, DCC capability queries, and diagnostics all enter through this function table.

## Risks
Several B/C/D stutter watermark writes appear to target `DCHUBBUB_ARB_VM_ROW_ALLOW_SR_EXIT_WATERMARK_A` instead of matching B/C/D fields, and some fractional bandwidth programming for sets B-D uses `watermarks->a` values. These may be inherited hardware quirks or copy-paste bugs and merit caution. VMID page-table base ORs in bit 0 as a noted hack.

## Test and Build Signals
Runtime signals include successful rIOMMU activation/prefetch, no timeout in host VM init, correct VM-row watermark behavior under bandwidth changes, DCC caps matching DCN2.1, and expected behavior when `skip_riommu_prefetch_wa` is set.
