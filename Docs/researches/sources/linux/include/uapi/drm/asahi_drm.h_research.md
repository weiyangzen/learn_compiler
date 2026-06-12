# Research: sources/linux/include/uapi/drm/asahi_drm.h

## Purpose
This header defines the DRM UAPI for the Asahi Apple GPU driver. It exposes parameter queries, GPU VM management, GEM allocation and binding, scheduling queues, command submission, synchronization, timestamps, and render/compute command payloads.

## Important APIs and Data Structures
`enum drm_asahi_ioctl_id` assigns ioctl IDs from `DRM_ASAHI_GET_PARAMS` through `DRM_ASAHI_SUBMIT`, and `DRM_IOCTL_ASAHI()` builds the final ioctl numbers. `drm_asahi_params_global` reports hardware features, GPU generation/variant/revision, chip and cluster topology, core masks, VM address ranges, kernel VA reservation requirements, submission limits, attachment limits, and command timestamp frequency.

VM and memory structs include `drm_asahi_vm_create`, `drm_asahi_vm_destroy`, `drm_asahi_gem_create`, `drm_asahi_gem_mmap_offset`, `drm_asahi_gem_bind_op`, `drm_asahi_vm_bind`, and `drm_asahi_gem_bind_object`. Queue and submission structs include `drm_asahi_queue_create`, `drm_asahi_queue_destroy`, `drm_asahi_sync`, `drm_asahi_cmd_header`, `drm_asahi_submit`, `drm_asahi_attachment`, `drm_asahi_cmd_render`, `drm_asahi_cmd_compute`, and `drm_asahi_get_time`.

## Control Flow
Userspace queries global parameters, creates a VM with a kernel-reserved VA window, creates GEM objects, binds or unbinds GEM ranges into the VM, creates a queue, submits a flat command buffer with optional in/out sync objects, and destroys queues/VMs when done. Command buffers are a sequence of headers plus variable payloads; render and compute commands can use barriers to order VDM/CDM subqueue work.

## Dependencies
The header includes `drm.h` for ioctl encoding and types. It relies on fixed-width UAPI typedefs, DRM sync object handles, and C++ linkage guards.

## Integration Points
It integrates with the Asahi DRM driver, Mesa userspace, firmware scheduling, GPU virtual memory, GEM/dma-buf handling, DRM syncobj/timeline synchronization, and command timestamp buffers. The command payloads are designed to be flat and pointer-free for easier virtualization or transport.

## Risks
The header documents strict extensibility rules: 64-bit alignment, explicit padding, MBZ padding checks, append-only ioctl IDs, no unions, and version updates for new fields or flags. Userspace must respect page alignment for binds, VM address limits, maximum commands per submission, command sizes, and barrier rules. Incorrect command-buffer sizing or stale feature assumptions can cause ioctl rejection or GPU faults.

## Test and Build Signals
Signals include UAPI compilation, Mesa Asahi builds, Asahi DRM ioctl tests, VM bind/unbind tests, GEM mmap and private-VM tests, syncobj/timeline submission tests, command-buffer parser tests, render/compute conformance workloads, and structure layout checks for padding-zero behavior.
