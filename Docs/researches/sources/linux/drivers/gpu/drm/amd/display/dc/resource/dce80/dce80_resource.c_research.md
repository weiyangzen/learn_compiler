# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dce80/dce80_resource.c

## Purpose
`dce80_resource.c` builds resource pools for DCE 8.0, 8.1, and 8.3 display hardware. It is structurally close to DCE60 but uses DCE8 register maps, DCE80 timing/HWSEQ code, different caps, larger cursor support, and sub-generation-specific clock-source layouts.

## Important APIs and Data Structures
- Public constructors: `dce80_create_resource_pool()`, `dce81_create_resource_pool()`, and `dce83_create_resource_pool()`.
- `dce80_res_pool_funcs` uses DCE80-specific destroy, link encoder, and panel control functions with DCE100 validation and stream-mapping callbacks.
- `res_cap`, `res_cap_81`, and `res_cap_83` define resource counts for DCE8 sub-generations.
- Static register tables cover DCE8 TG offsets, IPP, transform, mem input, OPP, link and stream encoders, AUX/I2C, audio, DMCU, ABM, panel control, clock sources, and HWSEQ.
- `link_enc_feature` describes DCE8 link encoder capability, and transmitter-to-PHY mapping drives register table selection.

## Control Flow
Each constructor allocates a DCE110-style pool and calls its sub-generation construct function. Construction assigns BIOS registers, caps, DC capability defaults, clock sources, DMCU/ABM/IRQ service, pipe resources, AUX/I2C engines including software I2C, plane caps, and `disable_dp_clk_share`. It then calls generic `resource_construct()` and constructs the DCE80 HW sequencer. DCE83 differs in reduced PLL availability and uses PLL1/PLL2-oriented clock-source assignment. Failures clean up through `dce80_resource_destruct()`.

## Dependencies
Dependencies include DCE8 and GMC7.1 register headers, DCE80 timing generator and HWSEQ code, DCE shared display block constructors, DCE100 resource validation/mapping helpers, DCE110 pool wrapper and shared stream encoder structures, DCE80 IRQ service, BIOS clock information, and generic resource construction.

## Integration Points
- Factory for DCE8-family hardware resource pools.
- Integrates with older DCE100 validation/stream mapping behavior.
- Provides per-generation link encoder creation through the resource callback table.
- Shares destructor and callback table across DCE80, DCE81, and DCE83 constructors.

## Risks
- Heavy duplication across three construct paths increases maintenance risk.
- Clock source count and PLL identity vary across sub-generations and external DP clock presence; mistakes affect clock-resource mapping.
- Software I2C resources are expected and destructed, so allocation failure handling must remain consistent.
- Static register tables must stay in sync with resource caps for every DCE8 variant.

## Test/Build Signals
- Build signals include DCE8 register macro expansion and successful linkage to DCE100/DCE110 shared helpers.
- Runtime signals include constructor success for DCE80/DCE81/DCE83, correct clock source counts, successful IRQ/HWSEQ setup, no allocation-path debugger breaks, and validation through the DCE100 callback path.
