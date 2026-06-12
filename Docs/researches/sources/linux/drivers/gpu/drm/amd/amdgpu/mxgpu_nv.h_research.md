# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.h

## Purpose

`mxgpu_nv.h` declares the Navi MXGPU mailbox protocol and public entry points used by the AMDGPU SR-IOV virtualization layer. It defines mailbox timeouts, request/event IDs, register offsets, and the exported Navi virtual-function operations object.

## Important APIs/Data Structures

- `NV_MAILBOX_POLL_ACK_TIMEDOUT`, `NV_MAILBOX_POLL_MSG_TIMEDOUT`, `NV_MAILBOX_POLL_FLR_TIMEDOUT`, and `NV_MAILBOX_POLL_MSG_REP_MAX` bound ACK, message, reset-completion, and reset retry behavior.
- `enum idh_request` lists VF-to-PF requests, including GPU access, init data, VF error logging, ready-to-reset, RAS poison, RAS error count, CPER dump, bad pages, critical-region checks, and remote RAS commands.
- `enum idh_event` lists PF-to-VF events and completions, including access readiness, FLR notification/completion, success/failure, query-alive, init-data readiness, RAS completions, bad-page notifications, unrecoverable error notification, and text messages.
- `extern const struct amdgpu_virt_ops xgpu_nv_virt_ops` publishes the implementation provided by `mxgpu_nv.c`.
- Public mailbox IRQ functions configure source callbacks, add IRQ IDs, acquire IRQs, and release IRQs.
- Mailbox register constants define control byte offsets and transmit/receive dword registers used by the NV implementation.

## Control Flow

This header does not execute logic directly. It provides the protocol constants that drive `mxgpu_nv.c`: request IDs are written to transmit dword 0, optional parameters occupy transmit dwords 1-3, expected event IDs are read from receive dword 0, and additional reply metadata is read from receive dwords 1-3.

The byte-level control offsets split `mmMAILBOX_CONTROL` into transmit and receive control bytes. The C implementation uses the transmit byte to set/clear valid and observe ACK, and the receive byte to ACK PF messages.

## Dependencies

- Requires AMDGPU core declarations for `struct amdgpu_device` and `struct amdgpu_virt_ops`, which are supplied by source files including this header after AMDGPU headers.
- The register offsets are Navi-specific and are consumed with AMDGPU register access macros in `mxgpu_nv.c`.
- Message IDs must match the PF/hypervisor mailbox ABI; they are not self-describing beyond their numeric values.

## Integration Points

- Included by `mxgpu_nv.c` to implement mailbox handling.
- Included by other AMDGPU initialization code that needs `xgpu_nv_virt_ops` or the mailbox IRQ setup functions.
- Coordinates with `navi10_ih.h` indirectly because mailbox interrupts are routed through SOC15/Navi interrupt handling.
- The RAS event/request IDs integrate with AMDGPU RAS paths that call the function pointers exposed in `xgpu_nv_virt_ops`.

## Risks

- The macro name `NV_MAIBOX_*` contains a spelling error, but it is consistently used. Renaming would be a source-compatible change only if all users are updated.
- Numeric IDs and register offsets are ABI/hardware contracts. Changing them would break PF/VF communication.
- The header defines `enum idh_request` and `enum idh_event` names that are also defined in `mxgpu_vi.h`; source files should not include both headers in one translation unit unless enum redefinition is avoided.
- Timeout values are policy decisions embedded in the ABI layer; too-short values can cause false failures, while too-long values can delay recovery.

## Test/Build Signals

- Compile checks should confirm no enum-name conflicts in translation units that include this header.
- Runtime validation should verify that ACK timeout, message timeout, and FLR timeout values align with PF behavior on supported Navi SR-IOV platforms.
- Interrupt registration tests should confirm source IDs 135 and 138 deliver receive and ACK mailbox interrupts expected by `mxgpu_nv.c`.
