# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_execbuffer.c

## Purpose

This file implements the `execbuffer2` ioctl path, which validates userspace batch submissions, resolves GEM handles to VMAs, reserves GPU virtual address space, applies relocations, optionally command-parses privileged batches, creates requests, wires synchronization fences, and queues work to GPU engines.

## Important APIs and Data Structures

The public entry point is `i915_gem_execbuffer2_ioctl()`. The central per-call state is `struct i915_execbuffer`, which contains ioctl args, copied exec objects, `struct eb_vma` records, selected GEM and intel contexts, target GT, batch VMAs, request array, relocation cache, fence array, ww locking context, capture lists, and composite fence state. `struct eb_vma` binds an exec object entry to an `i915_vma`, handle lookup node, reservation state, and relocation list links. `struct eb_fence` tracks syncobj, dma fence, timeline value, and chain-fence allocation.

## Control Flow

`i915_gem_execbuffer2_ioctl()` checks buffer count and generic execbuffer flags, copies the user exec object array, calls `i915_gem_do_execbuffer()`, and finally writes updated offsets back when relocation or placement changed them.

`i915_gem_do_execbuffer()` initializes `struct i915_execbuffer`, parses extensions and fence arrays, imports in-fence/out-fence fd state, builds the relocation lookup table, selects GEM context and engine, looks up VMAs, then enters ww locking. `eb_relocate_parse()` pins the engine, validates/reserves VMAs, relocates if required, and command-parses if needed. It falls back to `eb_relocate_parse_slow()` when inatomic relocation cannot proceed because user memory must fault or waits are needed.

Reservation is staged through `eb_validate_vmas()`, `eb_pin_vma()`, `eb_reserve()`, and `eb_unbind()`. It first tries existing placements, then increasingly aggressive unbinding and VM eviction passes. Relocation uses `reloc_cache`, `reloc_kmap()`, `reloc_iomap()`, `eb_relocate_entry()`, and per-object relocation loops. Request creation and submission flow through `eb_capture_stage()`, `eb_requests_create()`, `eb_submit()`, `eb_move_to_gpu()`, `eb_request_submit()`, `eb_requests_add()`, and fence signaling.

## Dependencies

This file depends on GEM object lookup and locking, VMA binding/pinning, i915 contexts and timelines, GT PM wakerefs, ring emission, command parser, eviction, clflush/domain helpers, syncobj and sync-file APIs, dma-resv/fence APIs, PXP protected-content validation, and user extension parsing.

## Integration Points

It is the main bridge between DRM userspace batch submission and i915 request scheduling. It updates context VMA handle LUTs, pins objects in the selected VM, marks objects active in dma-resv, interacts with command parser shadow batches, consumes and signals explicit sync objects, exports out-fences, and records error-capture lists on requests.

## Risks

This path is highly sensitive to deadlock, userspace pointer faults, reservation ordering, and partial state updates. Incorrect relocation handling can leave batch pointers stale and cause GPU hangs. Misordered request creation/addition can violate timeline lock ordering, especially with parallel contexts. Cache dirty handling in `eb_move_to_gpu()` is required before GPU reads. Error paths must release VMAs, requests, contexts, wakerefs, fences, buffer pool nodes, and copied relocation buffers exactly once.

## Test and Build Signals

Build signals include ioctl prototype consistency, platform flag definitions, and command parser availability. Runtime coverage should include execbuffer ABI tests, relocation and `I915_EXEC_NO_RELOC` tests, fence-array and timeline-syncobj tests, command-parser secure batch tests, userptr submit tests, protected-content rejection, parallel context submission, VM eviction stress, and GPU hang/error-capture tests.
