# Research: sources/linux/drivers/net/ethernet/intel/ice/virt/fdir.h

## Purpose
`virt/fdir.h` defines the VF Flow Director state structures and public SR-IOV FDIR API. It provides both real declarations for PCI IOV builds and no-op stubs for non-SR-IOV builds.

## Important APIs/Data Structures
`enum ice_fdir_ctx_stat` represents asynchronous programming state: ready, IRQ completion, or timeout. `struct ice_vf_fdir_ctx` stores the pending virtchnl opcode, completion status, Rx descriptor, validity flag, timer, and rule configuration pointer. `struct ice_vf_fdir` stores per-flow/tunnel filter counters, profile entry counters, hardware profile pointers, an IDR and list for rule tracking, a spinlock, and two contexts: `ctx_irq` and `ctx_done`. Declared APIs are add/delete filter handlers, init/exit, IRQ handler, and context flush.

## Control Flow
The header has compile-time selection. With `CONFIG_PCI_IOV`, callers get the real API. Without it, FDIR IRQ handling and context flushing are empty stubs; add/delete/init/exit declarations are omitted.

## Dependencies
It forward-declares `struct ice_vf`, `struct ice_pf`, and `struct ice_vsi`, but the structures use types from the broader ice and virtchnl environment such as `enum virtchnl_ops`, `union ice_32b_rx_flex_desc`, `struct ice_fd_hw_prof`, and `ICE_FLTR_PTYPE_MAX`.

## Integration Points
`struct ice_vf` embeds `struct ice_vf_fdir`. Virtchnl operations route FDIR opcodes to the handlers declared here. VF lifecycle code calls init/exit on create/reset/remove. The service task and control VSI Rx completion path use flush and IRQ helpers.

## Risks
The FDIR context pointers reference dynamically allocated rule configuration and must be synchronized with spinlock-protected validity flags. The header exposes enough internals that multiple files could manipulate `struct ice_vf_fdir` directly; changes should preserve ownership conventions used by `virt/fdir.c`.

## Test/Build Signals
Compile with `CONFIG_PCI_IOV=y` and `n`. Runtime validation should confirm per-VF FDIR state initializes cleanly, only one pending context exists, timeout and IRQ completions are processed, and reset/removal frees all IDR/list/profile state.
