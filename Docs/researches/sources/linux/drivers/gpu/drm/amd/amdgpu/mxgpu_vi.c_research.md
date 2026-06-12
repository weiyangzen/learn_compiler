# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_vi.c

## Purpose

`mxgpu_vi.c` implements VI-generation MXGPU support for AMDGPU SR-IOV virtual functions. It programs golden registers for supported VI ASICs and provides the older mailbox protocol used for VF/PF GPU access, reset coordination, and mailbox interrupts.

## Important APIs/Data Structures

- `xgpu_vi_init_golden_registers()` programs ASIC-specific golden register tables for `CHIP_FIJI` and `CHIP_TONGA`.
- Static register arrays (`xgpu_fiji_mgcg_cgcg_init`, `xgpu_fiji_golden_settings_a10`, `xgpu_fiji_golden_common_all`, `xgpu_tonga_mgcg_cgcg_init`, `xgpu_tonga_golden_settings_a11`, `xgpu_tonga_golden_common_all`) encode register/mask/value triples.
- `xgpu_vi_virt_ops` exports VI virtualization callbacks for full GPU access, release, reset, wait-reset, and a null VF error transmit hook.
- Mailbox helpers set transmit-valid, send PF ACKs, poll PF ACKs, poll expected messages, and process receive/ACK IRQs.
- IRQ source function tables (`xgpu_vi_mailbox_ack_irq_funcs`, `xgpu_vi_mailbox_rcv_irq_funcs`) connect mailbox set/process callbacks to `adev->virt`.

## Control Flow

Golden-register initialization switches on `adev->asic_type`. Fiji and Tonga each receive an MCG/CGCG table, an ASIC stepping-specific golden table, and a common golden table through `amdgpu_device_program_register_sequence()`. Any unsupported ASIC hits `BUG_ON()`.

Mailbox send flow begins with `xgpu_vi_mailbox_trans_msg()`, which writes the request into `mmMAILBOX_MSGBUF_TRN_DW0` and sets `TRN_MSG_VALID`. `xgpu_vi_send_access_requests()` polls `TRN_MSG_ACK`, clears transmit-valid, then waits for `IDH_READY_TO_ACCESS_GPU` for init, fini, or reset access requests. Release-only messages do not wait for a ready event.

Receive flow uses `xgpu_vi_mailbox_rcv_msg()`. For most events it first requires `RCV_MSG_VALID`; `IDH_FLR_NOTIFICATION_CMPL` is an exception because of a documented host-driver workaround. If receive dword 0 matches the expected event, the VF ACKs the PF and returns success.

Reset handling maps `xgpu_vi_request_reset()` to `IDH_REQ_GPU_RESET_ACCESS` and `xgpu_vi_wait_reset_cmpl()` to polling `IDH_FLR_NOTIFICATION_CMPL`. Mailbox receive IRQ handling only schedules host-FLR recovery when global GPU recovery is disabled and the received event is `IDH_FLR_NOTIFICATION`.

IRQ setup installs ACK and receive source functions, adds legacy client IRQ IDs 135 and 138, acquires both IRQs, and initializes `adev->virt.flr_work`.

## Dependencies

- Includes AMDGPU core, VI ASIC, BIF, GFX8, GMC8, SDMA3, Tonga IH, OSS, DCE, SMU, and reset headers.
- Uses VI mailbox field macros from BIF register headers, especially `MAILBOX_CONTROL`, `MAILBOX_MSGBUF_TRN_DW0`, and `MAILBOX_INT_CNTL` fields.
- Relies on AMDGPU register access macros with no KIQ (`RREG32_NO_KIQ`, `WREG32_NO_KIQ`).
- Uses reset-domain scheduling and `amdgpu_device_gpu_recover()` for deferred FLR handling.
- Uses global `amdgpu_gpu_recovery` to decide whether mailbox receive IRQs should trigger hypervisor-driven reset recovery.

## Integration Points

- The exported `xgpu_vi_virt_ops` is selected by AMDGPU virtualization setup for VI MXGPU devices.
- Golden register programming is called during VI device initialization when SR-IOV-specific golden settings are needed.
- Mailbox IRQ functions bind to `adev->virt.ack_irq` and `adev->virt.rcv_irq`.
- FLR work sets `AMDGPU_HOST_FLR` in an `amdgpu_reset_context` and hands recovery to common AMDGPU reset logic.
- Legacy IRQ client IDs distinguish this path from SOC15/Navi mailbox registration.

## Risks

- The VI mailbox protocol is simpler than the NV one and lacks an access mutex in this file, so callers must avoid concurrent mailbox transactions at higher layers.
- Polling uses millisecond delays up to `VI_MAILBOX_TIMEDOUT`; timeout behavior can stall init/reset paths.
- `IDH_FLR_NOTIFICATION_CMPL` bypasses the receive-valid check as a host workaround, which may accept stale data if mailbox state is not disciplined.
- `BUG_ON()` for unsupported ASIC types is severe; accidental calls on an unsupported VI-like ASIC would crash rather than fail gracefully.
- Receive IRQ recovery is gated by `!amdgpu_gpu_recovery`, so behavior differs depending on module/global recovery policy.
- The exported `.trans_msg` callback is intentionally `NULL`, so shared callers must check capabilities before sending arbitrary VF error messages through VI ops.

## Test/Build Signals

- Build coverage needs the VI register header set and AMDGPU SR-IOV code paths enabled.
- Golden-register validation should compare programmed tables on Fiji and Tonga and confirm unsupported ASICs never reach this function.
- Mailbox tests should exercise ACK polling, access request/release, reset request, reset completion polling, and FLR notification IRQ scheduling.
- Logs containing "Doesn't get ack from pf" or "RCV_MSG_VALID is not cleared" indicate PF/VF handshake or mailbox-valid clearing failures.
