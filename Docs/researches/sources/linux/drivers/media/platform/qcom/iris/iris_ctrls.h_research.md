# Research: sources/linux/drivers/media/platform/qcom/iris/iris_ctrls.h

## Purpose
`iris_ctrls.h` declares the Iris V4L2 control and firmware-capability programming interface. It exposes session capability initialization, control handler setup, and individual firmware property setters used from platform capability tables.

## Important APIs/data structures
The header declares `iris_ctrls_init()`, `iris_session_init_caps()`, generic setters such as `iris_set_u32_enum()` and `iris_set_u32()`, gen-specific setters for profile/level/header/rate/entropy, QP setters, rotation/flip/intra-refresh setters, and `iris_set_properties()`. The key data structure type in signatures is `enum platform_inst_fw_cap_type`.

## Control flow
The header supports two flows: creating V4L2 controls from per-session capabilities, and applying firmware properties during setup or dynamic control changes. Setter callbacks are selected by platform capability metadata and invoked through these prototypes.

## Dependencies
It includes `iris_platform_common.h` for firmware capability IDs and forward-declares `struct iris_core` and `struct iris_inst`.

## Integration points
Platform data references these setter functions in capability tables. Stream-on/common code calls property setters directly for stage and pipe reconfiguration. HFI command implementations receive resulting properties through `session_set_property`.

## Risks
Removing or changing a setter prototype can break platform tables even when local call sites compile. Gen1 and gen2 variants with similar names have different payload formats, so platform tables must point at the correct setter for the firmware generation.

## Test/build signals
Build coverage across all Iris platform files is the strongest signal for declaration drift. Runtime signals include controls appearing with correct ranges and firmware accepting all configured properties during stream start.
