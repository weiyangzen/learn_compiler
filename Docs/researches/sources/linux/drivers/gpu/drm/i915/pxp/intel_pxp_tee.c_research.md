# Research: sources/linux/drivers/gpu/drm/i915/pxp/intel_pxp_tee.c

## Purpose
Implements the MEI/TEE component backend for PXP firmware messaging and stream commands, including component bind/unbind and optional LMEM command buffer allocation.

## Important APIs/data structures
Exports `intel_pxp_tee_component_init/fini()`, `intel_pxp_tee_cmd_create_arb_session()`, `intel_pxp_tee_stream_message()`, and `intel_pxp_tee_end_arb_fw_session()`. Uses `pxp->pxp_component`, `tee_mutex`, `dev_link`, and `stream_cmd`.

## Control flow
Component init allocates a streaming command buffer on dGFX and registers a typed component. Bind stores MEI component ops, optionally loads/authenticates HuC via GSC, and initializes PXP HW if runtime active. Message IO sends then receives over component ops. Stream messages write into the pinned page and use `gsc_command`. Fini removes the component and frees resources.

## Dependencies
Depends on Linux component framework, i915 PXP TEE interface, GEM LMEM helpers, GT/HuC helpers, runtime PM scoped refs, and PXP command interfaces.

## Integration points
Selected by PXP core on legacy/non-GSC-engine full PXP platforms and for DG2 HuC via GSC backend-only use. Session code calls create/end firmware session helpers.

## Risks
Component binding is asynchronous, so callers can see `-ENODEV` until bound. Stream command is limited to one page. Firmware cleanup retries invalidation only three times.

## Test/build signals
Logs report component add failure, send/receive failures, output-size mismatches, HuC auth failures, and firmware status values for session commands.
