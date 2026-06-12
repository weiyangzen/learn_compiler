# Research: sources/linux/drivers/virt/vboxguest/vmmdev.h

## Purpose

`vmmdev.h` defines the local VirtualBox VMMDev wire protocol structures, constants, event bits, capability bits, and request payload layouts used by the vboxguest driver. It is the contract between the Linux guest driver and the VirtualBox host device.

## Important APIs/Data Structures

- `struct vmmdev_memory` describes the MMIO region containing event state.
- `struct vmmdev_request_header` prefixes every VMMDev request with size, version, type, return code, and requestor flags.
- Event constants include mouse, HGCM, display, restored, balloon, statistics, VRDP, and CPU hotplug bits, plus `VMMDEV_EVENT_VALID_EVENT_MASK`.
- Mouse, host-version, guest-info, capability-mask, hypervisor-info, event-ack, status, memory-balloon, heartbeat, core-dump, and HGCM request structures define all payloads used by this subset.
- `VMMDEV_ASSERT_SIZE()` checks structure sizes expected by the host ABI.

## Control Flow

The header itself has no runtime flow. In operation, callers allocate a request structure, initialize its header, fill request-specific fields, submit it through the VMMDev I/O port, and read status/output fields written by the host. The MMIO memory layout lets interrupt handling detect pending host events before issuing acknowledge requests.

## Dependencies

This header depends on Linux integer and size definitions, architecture bit width, and `linux/vbox_vmmdev_types.h` for shared enum and parameter types such as request types and HGCM parameter structures.

## Integration Points

- Used directly by all vboxguest source files in this group through `vboxguest_core.h`.
- Defines the ABI consumed by the VirtualBox host implementation.
- Provides constants used by Linux input integration, guest capability management, HGCM calls, heartbeat, memory ballooning, and event filtering.

## Risks

- Structure packing, field widths, and asserted sizes are ABI-critical. Any accidental layout change can break host communication.
- Several fields are declared as host-written output; using them before request completion or without byte/size expectations can misbehave.
- Event and capability masks must remain aligned with host-defined valid masks.
- `vmmdev_hgcm_cancel2.phys_req_to_cancel` is a 32-bit physical address, reinforcing the need for low memory request allocation.

## Test/Build Signals

Compile-time `VMMDEV_ASSERT_SIZE()` checks are the primary build signal. Runtime signals include successful MMIO validation, host version queries, guest info reporting, event acknowledgement, mouse status requests, memory balloon changes, heartbeat configuration, and HGCM operations.
