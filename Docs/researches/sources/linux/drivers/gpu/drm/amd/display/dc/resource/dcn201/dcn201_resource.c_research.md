# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn201/dcn201_resource.c

## Purpose

This file implements the DCN 2.0.1 resource pool, a smaller DCN2 variant with its own register tables, DML IP/SOC bounding boxes, caps, and hardware constructors. It reuses much of the DCN2 stream, bandwidth, writeback, and pipe-release logic while providing DCN201-specific block construction and link initialization.

## Important APIs/Data Structures

- `dcn201_create_resource_pool()` allocates `struct dcn201_resource_pool` and returns its embedded generic `resource_pool`.
- `dcn201_ip` and `dcn201_soc` are local DML IP/SOC bounding boxes initialized for this ASIC.
- `res_cap_dnc201`, `plane_cap`, `debug_defaults_drv`, and `config_defaults` define hardware limits and default validation/debug policy.
- `dcn201_res_pool_funcs` wires callbacks for link initialization, pool destruction, link encoder creation, bandwidth validation through DCN20, DML pipe population through DCN20, stream add/remove through DCN20, secondary-pipe acquisition, writeback population, plane-state patching, MCIF arbitration, and tiling/startup helpers.
- Factory functions create DCN201 variants of DPP, IPP, OPP, AUX, I2C, MPC, HUBBUB, DIO, timing generator, link encoder, clock source, audio, stream encoder, HWSEQ, and HUBP.
- `dcn201_acquire_free_pipe_for_layer()` customizes secondary-pipe acquisition to populate HUBP/IPP/DPP resources from the DCN201 pool.

## Control Flow

- `dcn201_create_resource_pool()` allocates the pool and calls `dcn201_resource_construct()`.
- Construction installs BIOS register mappings, sets `res_cap_dnc201`, configures DC caps and DCN2 color capabilities, applies DCN201 workarounds, creates two PLL clock sources and a DP DTO source, creates DCCG, initializes DML with `dcn201_soc`/`dcn201_ip`, and creates the DCN201 IRQ service.
- Per-pipe construction creates HUBP, IPP, and DPP for four pipes. Separate loops create OPPs, AUX/I2C engines, timing generators, MPC, HUBBUB, and DIO.
- `resource_construct()` then creates shared virtual/audio/stream resources from `res_create_funcs`, and `dcn201_hw_sequencer_construct()` attaches the hardware sequencer.
- Destruction in `dcn201_resource_destruct()` releases stream encoders, MPC, HUBBUB, DIO, per-pipe DPP/IPP/HUBP resources, IRQs, AUX/I2C, timing generators, OPPs, encoders, audio, clock sources, DCCG, and any other owned blocks.
- Link initialization `dcn201_link_init()` derives `link->dp_ss_off` from integrated BIOS information when present.

## Dependencies

- DCN20 common APIs from `dcn20_resource.h` for bandwidth validation, stream add/remove, DML population, pipe release, writeback arbitration, tiling/startup helpers, and unknown-plane patching.
- DCN201-specific hardware block headers and register offset/mask headers for DCCG, HUBP, HUBBUB, MPC, DPP, DIO, timing generator, link encoder, AUX/I2C, and IRQ service.
- DML display-mode structures for `dcn201_ip`, `dcn201_soc`, and `DML_PROJECT_DCN201`.
- BIOS integrated information for spread-spectrum link defaults.
- Generic resource framework for `resource_construct()` and link/audio/stream creation callbacks.

## Integration Points

- Higher-level DC initialization selects `dcn201_create_resource_pool()` for DCN 2.0.1 hardware.
- Generic resource handling calls `dcn201_res_pool_funcs`; most policy paths intentionally delegate to DCN20 helpers while block creation remains DCN201-local.
- DML integration uses local bounding boxes rather than the external DCN20 NV10/NV14/NV12 boxes.
- Link service integration uses DCN201 link encoder tables and `dcn201_link_init()` for DP spread-spectrum behavior.
- HW sequencing is bound by `dcn201_hw_sequencer_construct()` after all pool blocks are created.

## Risks

- `dcn201_res_pool_funcs.add_dsc_to_stream_resource` is `NULL`, and the resource caps do not create DSC blocks. Any new DSC-capable use on this variant would need explicit implementation.
- The resource cap name `res_cap_dnc201` appears typo-like but is the actual symbol used; renaming would require careful cross-checking.
- Pool size assumptions are fixed at four pipes and five MPCCs. Register tables and DML max values must stay aligned with those constants.
- The file reuses DCN20 bandwidth and stream helpers, so behavioral changes in DCN20 can affect DCN201 without local edits.
- Link spread-spectrum defaults depend on optional BIOS integrated info; missing BIOS data leaves the previous/default value untouched.
- Failure cleanup must match the subset of resources actually constructed; adding a new block requires updating both construction and destruction.

## Test/Build Signals

- Build signal: DCN201 register macros, constructors, and DCN20 helper prototypes must all resolve.
- Initialization signal: `dcn201_create_resource_pool()` should produce a pool with four pipes, two PLL clock sources plus DP DTO, valid IRQ service, and populated HUBP/IPP/DPP/OPP/TG/AUX/I2C arrays.
- Validation signal: modes should flow through `dcn20_validate_bandwidth()` and `dcn20_populate_dml_pipes_from_context()` using the DCN201 DML project and bounding boxes.
- Link signal: systems with integrated BIOS info should reflect `dp_ss_control` in `link->dp_ss_off`.
- Cleanup signal: constructor fault injection should call `dcn201_resource_destruct()` without double-freeing DCN20-owned-style resources or leaving DCN201-specific blocks allocated.
