# Research: sources/linux/drivers/gpu/drm/msm/disp/mdp_kms.h

## Purpose
`mdp_kms.h` declares the common base layer for MDP-backed MSM KMS drivers. It wraps `struct msm_kms`, defines shared IRQ-management state and callbacks, declares MDP capability bits, pipe and layer-mixer capability bits, and color-space conversion types.

## Important APIs/Data Structures
`struct mdp_kms_funcs` extends `struct msm_kms_funcs` with `set_irqmask()`. `struct mdp_kms` embeds `struct msm_kms` and stores the function table, IRQ dispatch state, handler list, vblank mask, and current hardware mask. `struct mdp_irq` describes transient IRQ handlers. Capability macros include `MDP_CAP_SMP`, `MDP_CAP_DSC`, `MDP_CAP_CDM`, `MDP_CAP_SRC_SPLIT`, pipe caps, and mixer caps. `enum csc_type` and `struct csc_cfg` define CSC matrix/bias/clamp data.

## Control Flow
`mdp_kms_init()` initializes the IRQ list and delegates to `msm_kms_init()` with the embedded base callback table. `mdp_kms_destroy()` delegates destruction. IRQ helper prototypes define the common flow where implementations update vblank masks, register transient handlers, dispatch status bits, and recompute hardware masks.

## Dependencies
The header depends on Linux clock/platform/regulator types, MDP format definitions, MSM driver and KMS base headers, and generated MDP common register enums. CSC configuration is implemented in `mdp_format.c`, while IRQ helper bodies are implemented in `mdp_kms.c`.

## Integration Points
MDP5 embeds `struct mdp_kms` in `struct mdp5_kms` and supplies the `set_irqmask()` implementation. Plane and mixer allocation use the capability bits defined here. CSC data returned by `mdp_get_default_csc_cfg()` is used by pipe programming.

## Risks
Any concrete KMS implementation must keep the base object as expected by `to_mdp_kms()`. Interrupt masks combine vblank and transient handlers, so stale masks can leave interrupts enabled or disabled incorrectly. Capability bits are used as allocator constraints and must reflect hardware accurately.

## Test/Build Signals
Compile signals include all concrete MDP implementations matching the callback contract. Runtime validation includes proper IRQ mask changes, correct YUV pipe detection through `pipe_supports_yuv()`, and successful CSC lookup for all enum values below `CSC_MAX`.
