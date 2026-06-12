# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_mem_input.h

## Purpose
`dce_mem_input.h` defines the DCE memory input register contract and wrapper object. It lists per-generation DCP, DMIF, DVMM, MC hub, and DCHUB registers and field masks used by the DCE memory input implementation to program plane fetch, tiling, watermarks, DMIF buffers, page table behavior, and surface flips.

## Important APIs/Data Structures
- `TO_DCE_MEM_INPUT()` converts a generic `struct mem_input *` into `struct dce_mem_input *`.
- Register-list macros: `MI_DCE_BASE_REG_LIST()`, `MI_DCE_PTE_REG_LIST()`, SI-only `MI_DCE6_REG_LIST()`, `MI_DCE8_REG_LIST()`, `MI_DCE11_2_REG_LIST()`, `MI_DCE11_REG_LIST()`, and `MI_DCE12_REG_LIST()`.
- Field-list macros cover DCP fields, GFX6/GFX8/GFX9 tiling fields, PTE fields, DMIF watermark fields, DCE12 low-power/stutter fields, and DCHUB FB/AGP location fields.
- `struct dce_mem_input_registers` stores offsets for graphics enable/control, size/pitch/rotation, surface addresses, flip/update, DMIF watermark/buffer registers, MC hub read request limit, and DCHUB location registers.
- `struct dce_mem_input_shift` and `struct dce_mem_input_mask` are generated from `MI_REG_FIELD_LIST`.
- `struct dce_mem_input_wa` stores a single-head DMIF read-request workaround value.
- `struct dce_mem_input` embeds `struct mem_input` and stores register, shift, mask, and workaround data.
- Constructors declared for base DCE, SI DCE60, DCE112, and DCE120.

## Control Flow
This header does not execute code. It defines the tables and object shape consumed by `dce_mem_input.c`. Initialization flow is: a resource constructor chooses a generation macro set, fills static `dce_mem_input_registers`/shift/mask tables, then calls one of the constructors to bind those tables to an instance and select a function table.

## Dependencies
- Includes `dc_hw_types.h` and `mem_input.h`.
- Requires generated register symbols and field names used by `SRI`, `SR`, `SF`, and the local `SFB` macro.
- Uses `CONFIG_DRM_AMD_DC_SI` to expose DCE6-specific registers and fields.
- The DCE12 lists depend on DCHUB registers and GFX9 tiling field names.

## Integration Points
- Resource code for each ASIC generation expands these macros into static register and field tables.
- `dce_mem_input.c` uses `masks` to infer which generation-specific tiling/watermark registers are available.
- The generic memory input interface sees only `struct mem_input`; this header supplies the private DCE data needed by the implementation.

## Risks
- The visible file contains a duplicated `#define MI_DCE6_MASK_SH_LIST(mask_sh)\` line before the actual macro body, which is a preprocessor/build risk in SI-enabled builds.
- Field names are shared across generations but have different prefixes (`DCP0_`, `DMIF_PG0_`, unprefixed), so a mismatched macro set can produce invalid shift/mask initializers.
- Some fields are optional by generation, such as PTE, hardware rotation, urgent-level, low-power, and DCHUB registers; implementation must guard optional writes.
- The field-list macro ends with a trailing backslash after `AGP_BOT`, which can make future edits fragile.

## Test/Build Signals
- Compiling resource table initializers for DCE6, DCE8, DCE11, DCE11.2, and DCE12 validates most of this header.
- SI configuration is important because it exercises the DCE6-only register and mask paths.
- Runtime signals include successful plane programming, flips, watermarks, tiling modes, DCHUB location programming, and DMIF buffer allocation.
