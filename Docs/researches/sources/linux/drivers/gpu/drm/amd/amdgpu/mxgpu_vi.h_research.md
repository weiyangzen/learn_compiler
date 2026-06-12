# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_vi.h

## Purpose

`mxgpu_vi.h` declares the VI-generation MXGPU mailbox protocol, timeout constants, public IRQ setup helpers, golden-register initialization entry point, and exported virtualization operations object.

## Important APIs/Data Structures

- `VI_MAILBOX_TIMEDOUT` bounds mailbox polling, and `VI_MAILBOX_RESET_TIME` records the reset timing constant for the VI mailbox path.
- `enum idh_request` defines VF-to-PF messages supported by the VI protocol: GPU init/fini/reset access requests, init/fini release messages, and VF error logging.
- `enum idh_event` defines PF-to-VF events: clear buffer, ready-to-access, FLR notification, FLR completion, and text message.
- `extern const struct amdgpu_virt_ops xgpu_vi_virt_ops` publishes the implementation in `mxgpu_vi.c`.
- Public declarations expose golden-register programming and mailbox IRQ setup/add/get/put functions.

## Control Flow

This header supplies constants and declarations only. In `mxgpu_vi.c`, request IDs are transmitted through mailbox dword 0, selected access requests wait for `IDH_READY_TO_ACCESS_GPU`, and reset waiting polls for `IDH_FLR_NOTIFICATION_CMPL`.

The timeout macro is used by ACK, message, and receive-valid-clear polling loops. The function declarations are called by broader AMDGPU VI initialization to install mailbox IRQ callbacks and manage IRQ references.

## Dependencies

- Depends on surrounding AMDGPU declarations for `struct amdgpu_device` and `struct amdgpu_virt_ops`.
- The request and event enum names overlap with `mxgpu_nv.h`, so the two headers are intended for separate implementation units rather than combined inclusion.
- The implementation depends on VI BIF mailbox register field definitions, but this header itself does not include those register headers.

## Integration Points

- Included by `mxgpu_vi.c`.
- Consumed by AMDGPU VI/SR-IOV setup to call `xgpu_vi_init_golden_registers()` and bind `xgpu_vi_virt_ops`.
- Mailbox IRQ declarations integrate the VI virtual-function mailbox with AMDGPU IRQ registration and reset handling.

## Risks

- Protocol IDs are hardware/PF ABI values; changing them would break communication with the hypervisor.
- The VI protocol lacks the newer NV RAS and init-data request/event IDs, so shared virtualization code must account for the smaller capability set.
- `VI_MAILBOX_RESET_TIME` is declared here but not used inside the listed implementation file, which can confuse readers about reset timing ownership.
- Header guard and enum names are global within a translation unit; accidental inclusion with the NV header would cause enum redefinition conflicts.

## Test/Build Signals

- Compile coverage should ensure callers include AMDGPU core types before using this header's declarations.
- VI SR-IOV boot and reset tests should confirm that `VI_MAILBOX_TIMEDOUT` is sufficient for PF responses.
- Integration checks should verify that `xgpu_vi_virt_ops` is selected only for VI MXGPU devices and not for Navi devices that require the larger NV protocol.
