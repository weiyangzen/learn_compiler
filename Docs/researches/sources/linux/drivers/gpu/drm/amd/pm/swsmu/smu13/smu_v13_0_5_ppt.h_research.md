# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_5_ppt.h

## Purpose

This header declares the public SMU 13.0.5 PPT installation hook and one ASIC-specific UMD p-state clock constant. It is the minimal interface used by the broader SMU initialization code to select the 13.0.5 powerplay implementation.

## Important APIs and Data Structures

- `smu_v13_0_5_set_ppt_funcs(struct smu_context *smu)`: external function implemented in `smu_v13_0_5_ppt.c`. It installs the 13.0.5 `pptable_funcs`, feature map, table map, driver interface version, APU flag, and message-control configuration into an existing `struct smu_context`.
- `SMU_13_0_5_UMD_PSTATE_GFXCLK`: constant value `700`, used by the C implementation when emitting the middle GFX clock state for UMD p-state style clock-level output.
- Include guard `__SMU_V13_0_5_PPT_H__`: prevents duplicate declarations.

The header does not define new structures. It relies on `struct smu_context` being visible to consumers through surrounding SMU headers.

## Control Flow

There is no executable control flow in this header. The intended control flow is external: ASIC discovery code includes this header, calls `smu_v13_0_5_set_ppt_funcs()`, and then the common SMU framework drives behavior through the function table installed by that call.

The `SMU_13_0_5_UMD_PSTATE_GFXCLK` macro feeds the clock-reporting flow in `smu_v13_0_5_ppt.c`, specifically the GFX/SCLK branch of `smu_v13_0_5_emit_clk_levels()`.

## Dependencies

- Consumers need a declaration of `struct smu_context`, normally supplied by the SMU core headers included before or around this file.
- The function implementation depends on the SMU 13.0.5 C file and its firmware-interface includes, but this header itself has no direct include dependencies beyond the implicit type declaration context.

## Integration Points

- It is included by `smu_v13_0_5_ppt.c` for the local prototype and macro.
- It is expected to be included by ASIC selection or SMU setup code that needs to bind SMU 13.0.5 behavior into `struct smu_context`.
- The GFX clock macro creates a small contract between the header and sysfs clock-level formatting in the implementation.

## Risks

- Because the header does not include the definition or forward declaration of `struct smu_context`, standalone inclusion before any SMU context declaration would fail under strict compilation.
- `SMU_13_0_5_UMD_PSTATE_GFXCLK` is a fixed MHz value. If firmware or product policy changes the standard UMD p-state, the sysfs output can become misleading unless this macro is updated with the implementation.
- The header exposes only the setup hook; all behavior depends on correct installation and lifetime handling in the C implementation.

## Test/Build Signals

- A compile signal is that files including this header can resolve `struct smu_context` and link against `smu_v13_0_5_set_ppt_funcs()`.
- Runtime bring-up should show that calling the setup hook assigns non-null `smu->ppt_funcs`, selects the 13.0.5 maps, and enables the 13.0.5-specific clock output path that uses the UMD GFX clock constant.
