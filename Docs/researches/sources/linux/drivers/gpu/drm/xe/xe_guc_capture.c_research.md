# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_capture.c

## Purpose

This file manages GuC error-state capture register lists and parsed capture output. It defines platform-specific register descriptor tables, builds firmware-facing capture lists for ADS, parses GuC state-capture log output after engine resets, matches captured nodes to exec queues, supports manual capture fallback, and prints engine snapshots in descriptor order.

## Important APIs/Data Structures

- Static register descriptor tables define global, engine-class, and engine-instance capture registers for Xe LP, Xe HPG, and Xe3p+ variants.
- `struct xe_guc_state_capture` stores descriptor lists, ADS list caches, null-list cache, preallocated parsed-node cache, and output list.
- `struct __guc_capture_parsed_output` groups global/class/instance register dumps with engine class, instance, GuC id, LRCA, source, and lock state.
- Public APIs include `xe_guc_capture_init()`, `xe_guc_capture_steered_list_init()`, `xe_guc_capture_getlistsize()`, `xe_guc_capture_getlist()`, `xe_guc_capture_getnullheader()`, `xe_guc_capture_ads_input_worst_size()`, `xe_guc_capture_process()`, `xe_guc_capture_get_matching_and_lock()`, `xe_engine_manual_capture()`, `xe_engine_snapshot_capture_for_queue()`, `xe_engine_snapshot_print()`, and `xe_guc_capture_put_matched_nodes()`.

## Control Flow

Initialization allocates `guc->capture`, selects a platform register-list table from graphics version, and initializes cache/output lists. ADS population asks for worst-case sizes, null headers, and concrete lists. List creation combines base descriptor tables with optional runtime-generated steered register extension lists for render/compute DSS steering.

Runtime processing begins on `XE_GUC_ACTION_STATE_CAPTURE_NOTIFICATION`. `xe_guc_capture_process()` copies GuC log-buffer state, handles overflow/invalid offsets, extracts capture groups from the state-capture log region, updates the log read pointer, clears flush flags, and sends a flush-complete action from the G2H handler context. Extraction parses group headers and per-list headers, allocates preallocated nodes, splits global/class/instance data, clones common parts for dependent-engine resets, clips to preallocated register capacity, and pushes complete nodes to `outlist`.

During devcoredump, queue matching searches `outlist` for matching engine class, physical instance, GuC id, and LRCA. If GuC capture is missing, manual capture reads the descriptor-defined registers directly through MMIO or MCR steering and creates a manual node.

## Dependencies

The file depends on GuC capture/log/action ABI headers, GT and engine register definitions, GuC CT send helpers, GuC log buffer layout, hardware engine/LRC/exec queue types, devcoredump state, MCR steering, MMIO helpers, DRM managed allocation, and Xe map helpers.

## Integration Points

ADS uses capture APIs to publish firmware capture lists. CT dispatch calls capture processing for state-capture notifications. Timeout/devcoredump paths call matching, manual capture, snapshot capture, printing, and cleanup. Topology steering information from `gt->fuse_topo` is used to create extended steered lists.

## Risks

Capture parsing handles a circular log buffer and must tolerate overflow, partial captures, unknown capture types, and back-to-back dependent resets. Preallocation avoids runtime allocation in error paths but can clip if sizing is wrong. Descriptor ordering for 64-bit registers is validated with warnings and must remain low-dword then high-dword. VF paths skip capture. The print path still dereferences live GT/engine pointers, noted by an in-file FIXME.

## Test/Build Signals

Build signals include descriptor table type correctness and ABI compatibility. Runtime signals include capture-size diagnostics, `xe_guc_STATE_CAPTURE_EVENT_STATUS_NOSPACE`-related warnings from associated paths, successful state-capture notification handling, devcoredump output showing GuC or manual capture source, and absence of parser `-EIO`/misalignment messages.
