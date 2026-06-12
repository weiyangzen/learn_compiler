# Research: sources/linux/drivers/media/platform/mediatek/mdp3/mtk-mdp3-comp.h

## Purpose
Defines the MediaTek MDP3 component model and command-queue register helper macros. It is the shared contract used by the MDP3 core, component configuration, and CMDQ submission paths to describe engines such as RDMA, RSZ, WROT, WDMA, color, HDR, split, merge, overlay, and path endpoints.

## Important APIs/Data Structures
`MM_REG_WRITE_MASK`, `MM_REG_WRITE`, `MM_REG_WAIT`, `MM_REG_CLEAR`, `MM_REG_SET_EVENT`, and poll macros wrap `cmdq_pkt_*` operations with MDP register-base arithmetic. `enum mtk_mdp_comp_id` is the public component namespace. `enum mdp_comp_type` groups components by behavior. `struct mdp_comp_data`, `struct mdp_comp`, `struct mdp_comp_ctx`, and `struct mdp_comp_ops` describe component metadata, runtime state, frame context, and per-component callbacks. Exported declarations include `mdp_comp_config`, clock helpers, and `mdp_comp_ctx_config`.

## Control Flow
The header does not execute logic itself, but it shapes the control flow of CMDQ programming. A caller builds an `mdp_comp_ctx` from firmware frame parameters, then invokes component ops in the order expected by the command submission path: initialize component state, configure frame-level registers, configure subframes, wait for events, advance subframes, and run post-processing.

## Dependencies
Depends on `mtk-mdp3-cmdq.h` for `struct mdp_cmdq_cmd` and CMDQ packet access, and on image IPI structures referenced in `mdp_comp_ctx`. It also relies on Linux clock, device, and I/O types through included component users.

## Integration Points
Integrated by `mtk-mdp3-core.h` through `struct mdp_dev::comp`, by component setup and destruction, and by command execution that consumes `struct mdp_comp_ctx` entries. The component IDs must align with platform data and firmware path descriptions.

## Risks
The enum values are externally meaningful and must remain stable for platform data and firmware routing. Register helper masks depend on `ofst##_MASK` definitions being correct. Clock counts, GCE events, aliases, and subsystem IDs must match device tree resources or command packets can program the wrong block.

## Test/Build Signals
Build coverage comes from compiling the MDP3 driver and any component implementation that includes this header. Runtime signals include successful component probing, clock enable/disable logs, CMDQ packet completion, and absence of register-poll or wait-event timeouts.
