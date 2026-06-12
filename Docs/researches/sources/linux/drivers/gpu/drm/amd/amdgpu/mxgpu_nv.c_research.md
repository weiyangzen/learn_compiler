# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c

## Purpose

`mxgpu_nv.c` implements Navi-generation AMDGPU SR-IOV virtual function mailbox support. It lets a VF request exclusive GPU access from the PF/hypervisor, coordinate FLR/reset events, exchange initialization metadata, and relay RAS-related commands and notifications through mailbox registers.

## Important APIs/Data Structures

- `xgpu_nv_virt_ops` is the exported `struct amdgpu_virt_ops` implementation for NV MXGPU. It wires mailbox helpers into AMDGPU virtualization callbacks: full GPU access request/release, init data request, reset request, reset readiness/waiting, generic message transmit, RAS poison/error-count/CPER/bad-page/critical-region/remote-command hooks.
- `xgpu_nv_mailbox_set_irq_funcs()`, `xgpu_nv_mailbox_add_irq_id()`, `xgpu_nv_mailbox_get_irq()`, and `xgpu_nv_mailbox_put_irq()` expose mailbox interrupt setup and lifetime management.
- `enum idh_request` and `enum idh_event` values come from `mxgpu_nv.h` and define the PF/VF protocol messages.
- `adev->virt.access_req_mutex` serializes mailbox access request handshakes.
- `adev->virt.req_init_data_ver`, `adev->virt.init_data_header`, and `adev->virt.fw_reserve.checksum_key` are populated from PF replies.
- Work items stored in `adev->virt` (`flr_work`, `req_bad_pages_work`, `handle_bad_pages_work`) defer recovery and RAS data-exchange work out of IRQ context.

## Control Flow

Mailbox transmit starts in `xgpu_nv_mailbox_trans_msg()`. It first clears the VF transmit-valid bit until the PF ACK state is no longer asserted, writes request and three data dwords into transmit registers, sets transmit-valid, polls for PF ACK, then clears transmit-valid again.

Synchronous request helpers call `xgpu_nv_send_access_requests_with_param()`. That function rejects requests while the device is in RMA/unrecoverable state, transmits the request, maps selected requests to expected `idh_event` replies, and polls `xgpu_nv_poll_msg()` for completion. It retries expected replies up to five times, except for legacy `IDH_REQ_GPU_INIT_DATA` fallback where missing support sets `req_init_data_ver` to zero. Successful init-data replies record V2 offset/size metadata or fall back to V1 defaults. GPU init/reset access replies also retrieve a checksum key from receive dword 2.

Reset handling is split between explicit requests and host notifications. `xgpu_nv_request_reset()` retries `IDH_REQ_GPU_RESET_ACCESS` up to `NV_MAILBOX_POLL_MSG_REP_MAX` times. `xgpu_nv_ready_to_reset()` sends `IDH_READY_TO_RESET`, and `xgpu_nv_wait_reset()` polls for `IDH_FLR_NOTIFICATION_CMPL`. IRQ-driven `IDH_FLR_NOTIFICATION` and unrecoverable notifications schedule `flr_work`, which finalizes data exchange and may call `amdgpu_device_gpu_recover()` with `AMDGPU_HOST_FLR`.

RAS notifications are handled in both sync and IRQ paths. Bad-page ready/notification IRQs ACK the mailbox and schedule data-exchange or bad-page request work when SR-IOV runtime is active. Unrecoverable error notification marks `ras->is_rma`, logs the halted runtime-services state, and schedules reset-domain recovery. RAS command callbacks build the required mailbox payloads, including splitting 64-bit CPER pointers and critical-region addresses into high/low dwords.

## Dependencies

- Includes AMDGPU core virtualization, reset, SOC15, Navi10 IH, NBIO, and GC register headers.
- Uses register access macros such as `RREG32_NO_KIQ`, `WREG32_NO_KIQ`, `RREG8`, and `WREG8` against mailbox control and message-buffer offsets from `mxgpu_nv.h`.
- Uses kernel timing primitives (`mdelay`, `msleep`, `ktime_get`, `ktime_to_ms`) for polling.
- Integrates with RAS helpers (`amdgpu_ras_get_context()`, `amdgpu_ras_is_rma()`), SR-IOV runtime checks, reset domains, and `amdgpu_device_gpu_recover()`.
- Registers interrupt sources through `amdgpu_irq_add_id()`, `amdgpu_irq_get()`, and `amdgpu_irq_put()` using SOC15 BIF client IDs.

## Integration Points

- The global `xgpu_nv_virt_ops` is consumed by AMDGPU virtualization setup for Navi-family MXGPU VFs.
- Mailbox IRQ sources are attached to `adev->virt.ack_irq` and `adev->virt.rcv_irq`, using BIF source IDs 135 and 138.
- Reset work interacts with `adev->reset_domain` and sets `AMDGPU_HOST_FLR` in an `amdgpu_reset_context`.
- Data-exchange helpers (`amdgpu_virt_init_data_exchange()`, `amdgpu_virt_fini_data_exchange()`, `amdgpu_virt_request_bad_pages()`) are invoked around bad-page and reset workflows.
- RAS callbacks allow higher-level RAS code to ask the PF for error counts, CPER dumps, bad pages, poison handling, critical-region checks, and remote commands.

## Risks

- Mailbox correctness depends on tight PF/VF protocol ordering. `xgpu_nv_mailbox_peek_msg()` explicitly assumes it is called in IRQ context where receive-valid is already set; use outside that assumption may observe stale or invalid data.
- Polling loops block for up to hundreds or thousands of milliseconds; repeated reset retries can amplify recovery latency.
- `xgpu_nv_mailbox_trans_msg()` intentionally continues after ACK timeout, which can preserve forward progress but may leave later request state ambiguous.
- The `event` variable uses `-1` with an enum type. This is a common sentinel pattern here, but changes to enum typing or compiler warnings could expose fragility.
- Work scheduling uses try-locks for reset-domain reads in bad-page paths; skipped work is possible if the reset domain is busy.
- RMA state changes halt mailbox request flows with `-ENODEV`, so callers must tolerate persistent failure after unrecoverable notifications.

## Test/Build Signals

- Build coverage requires AMDGPU with SR-IOV/MXGPU and Navi mailbox register headers enabled.
- Useful runtime signals include debug logs for successful receive messages, errors for PF ACK/message timeouts, and the unrecoverable VF state error.
- Reset tests should exercise `IDH_FLR_NOTIFICATION`, `IDH_FLR_NOTIFICATION_CMPL`, and host-FLR recovery scheduling.
- RAS validation should cover poison handling for UMC IP versions before and after 12.0.0, CPER dump pointer splitting, bad-page ready/notification IRQs, and RMA behavior after `IDH_UNRECOV_ERR_NOTIFICATION`.
