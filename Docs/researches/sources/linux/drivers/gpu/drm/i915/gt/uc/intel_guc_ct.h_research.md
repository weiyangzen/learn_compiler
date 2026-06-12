# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_guc_ct.h

## Purpose
`intel_guc_ct.h` defines the public state and API for buffer-based GuC Command Transport, the replacement for MMIO-only host-to-GuC and GuC-to-host communication.

## Important APIs/Data Structures
`struct intel_guc_ct_buffer` models a CTB descriptor plus command ring, including descriptor/cmd pointers, size, reserved space, local head/tail/space, lock, and broken flag. `struct intel_guc_ct` owns the GGTT VMA, enabled flag, send/receive CTBs, receive tasklet, wait queue, pending/incoming request lists, worker, stall timing, and debug dead-CT fields.

Exported APIs cover early/init/fini/enable/disable, `intel_guc_ct_send()`, `intel_guc_ct_event_handler()`, `intel_guc_ct_print_info()`, and helpers for enabled state and maximum queue wait estimation. `INTEL_GUC_CT_SEND_NB`, `INTEL_GUC_CT_SEND_G2H_DW_MASK`, and `MAKE_SEND_FLAGS()` define nonblocking-send flags and expected G2H space reservation.

## Control Flow
The header documents that callers allocate/init CT state, enable it after GuC setup, send actions with optional response buffers, handle interrupts through the event handler, and disable/fini during teardown or reset.

## Dependencies
It includes kernel interrupt, spinlock, stack depot, workqueue, ktime, waitqueue headers, and `intel_guc_fwif.h` for GuC CTB/FW ABI types such as `struct guc_ct_buffer_desc`.

## Integration Points
`struct intel_guc` embeds this CT state. GuC send helpers and notification IRQ paths use this API to transport H2G/G2H messages. Debugfs uses `intel_guc_ct_print_info()` to report channel state.

## Risks
Because the CT state is exposed in the header, users can observe but must not bypass the locking and atomic-space rules enforced in the implementation. Nonblocking flag construction requires the expected G2H length to fit the mask and be accurate enough for receive-buffer credit accounting.

## Test/Build Signals
Compilation catches layout and prototype mismatches. Runtime health is visible through enabled state, CT buffer space/head/tail debug output, and send return codes such as `-ENODEV`, `-EBUSY`, `-EPIPE`, and transport-specific protocol errors.
