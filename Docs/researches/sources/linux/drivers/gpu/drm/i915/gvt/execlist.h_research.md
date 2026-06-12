# Research: sources/linux/drivers/gpu/drm/i915/gvt/execlist.h

## Purpose
`execlist.h` defines the guest-visible execlist descriptor, status, context status, and per-vGPU bookkeeping structures used by GVT execlist submission emulation.

## Important APIs and Data Structures
The bitfield structures `execlist_ctx_descriptor_format`, `execlist_status_format`, `execlist_context_status_pointer_format`, and `execlist_context_status_format` mirror hardware-defined dword layouts. `struct execlist_ring_context` describes the first 52 dwords of a logical ring context image, including ring registers, batch buffer state, indirect context pointers, timestamp, and PDP entries.

`struct intel_vgpu_elsp_dwords` stores the four dwords written to ELSP. `struct intel_vgpu_execlist_slot` holds a pair of descriptors and a slot index. `struct intel_vgpu_execlist` ties slots, running/pending pointers, ELSP data, a vGPU pointer, and an engine pointer together.

## Control Flow
The header supports a flow where MMIO code records ELSP dwords, `intel_vgpu_submit_execlist()` consumes them, and `execlist.c` mutates the running and pending slot pointers while updating status structures in virtual MMIO and guest memory.

## Dependencies
The header includes Linux types and forward-declared types through users such as `gvt.h`. It relies on i915 engine definitions where `const struct intel_engine_cs` and engine indices are available.

## Integration Points
`struct intel_vgpu_submission` in `gvt.h` embeds one `struct intel_vgpu_execlist` per engine. The declared functions are used by submission initialization, cleanup, and the ELSP submission path.

## Risks
Because the bitfields mirror hardware formats, compiler layout assumptions and dword ordering are important. Incorrect descriptor interpretation would affect privilege mode, context ID, LRCA, and scheduling decisions. The ring context structure captures a fixed context-image prefix and must track hardware generation expectations.

## Test and Build Signals
The build should catch missing engine and type declarations through users of this header. Runtime validation depends on guest workloads submitting valid descriptors, CSB/status updates matching guest driver expectations, and reset paths reinitializing each engine's execlist state.
