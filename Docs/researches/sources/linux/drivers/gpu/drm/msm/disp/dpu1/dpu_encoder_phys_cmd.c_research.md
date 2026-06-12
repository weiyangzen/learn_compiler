# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_encoder_phys_cmd.c

## Purpose
`dpu_encoder_phys_cmd.c` implements the command-mode physical encoder. It programs command-mode CTL/INTF/pingpong topology, configures tearcheck, manages TE and pingpong completion IRQs, and provides the `dpu_encoder_phys_ops` behavior for DSI command panels.

## Important APIs/Data Structures
The file builds on `struct dpu_encoder_phys_cmd`, using `stream_sel`, `serialize_wait4pp`, pingpong timeout accounting, and a command-vblank wait queue. Important routines include `_dpu_encoder_phys_cmd_update_intf_cfg()`, `dpu_encoder_phys_cmd_tearcheck_config()`, `_dpu_encoder_phys_cmd_wait_for_idle()`, `dpu_encoder_phys_cmd_wait_for_commit_done()`, and `dpu_encoder_phys_cmd_init()`. IRQ handlers cover pingpong done, TE read pointer, CTL start, and underrun.

## Control Flow
Mode set records interrupt indices from CTL, pingpong or INTF TE, and INTF underrun capabilities. Enable configures split routing, CTL interface configuration, pingpong binding, command-mode compression/widebus flags, tearcheck, and pending INTF flush. Before kickoff the encoder waits for the prior pingpong done, clears failed kickoff state on timeout, and disables autorefresh. Post-kickoff reconnects external TE. Commit completion waits for CTL_START when available and pending, otherwise waits for pingpong done.

## Dependencies
The implementation depends on `dpu_core_irq` registration, pingpong and INTF tearcheck ops, CTL setup/flush ops, DPU tracepoints, DRM mode refresh helpers, DPU clock lookup for vsync, snapshot capture for timeout diagnostics, and parent encoder helpers for DSC, widebus, split, and frame callbacks.

## Integration Points
It plugs into the virtual encoder through the ops initialized in `dpu_encoder_phys_cmd_init_ops()`. It integrates with command panels through TE/read-pointer interrupts, with CTL through `setup_intf_cfg()` and CTL_START waits, and with INTF for DPU 5+ TE handling. For older hardware, pingpong provides TE handling.

## Risks
Timeout paths mark `enable_state` as `DPU_ENC_ERR_NEEDS_HW_RESET`, unregister RDPTR on logged failures, and can signal panel-dead after repeated pingpong timeouts. Bad vsync clock rates skip tearcheck setup. Master/slave split role controls vblank and CTL_START registration, so role errors can break synchronization.

## Test/Build Signals
Compile should validate op signatures and hardware callback availability. Runtime signals include TE read-pointer vblank delivery, pingpong done frame completion, CTL_START waits completing, no repeated `kickoff timeout` logs, and correct behavior across DPU pre-5 and 5+ tearcheck paths.
