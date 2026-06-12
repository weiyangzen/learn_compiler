# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_capture.h

## Purpose

This header declares the GuC capture interface used by ADS, CT event handling, engine timeout handling, and devcoredump printing. It also provides inline conversion from GuC/Xe engine classes to capture-list class ids.

## Important APIs/Data Structures

- `xe_guc_class_to_capture_class()` maps GuC render and compute classes to the shared render/compute capture class, maps GSC other explicitly, and leaves video, video enhance, and blitter classes as their ABI ids.
- `xe_engine_class_to_guc_capture_class()` composes Xe engine-class to GuC-class mapping with capture-class mapping.
- List APIs: `xe_guc_capture_getlist()`, `xe_guc_capture_getlistsize()`, `xe_guc_capture_getnullheader()`, `xe_guc_capture_ads_input_worst_size()`, and `xe_guc_capture_get_reg_desc_list()`.
- Runtime APIs: `xe_guc_capture_process()`, `xe_guc_capture_get_matching_and_lock()`, `xe_guc_capture_put_matched_nodes()`, and `xe_guc_capture_steered_list_init()`.
- Snapshot APIs: `xe_engine_manual_capture()`, `xe_engine_snapshot_capture_for_queue()`, and `xe_engine_snapshot_print()`.
- `xe_guc_capture_init()` allocates and initializes capture state.

## Control Flow

The header itself only implements class conversion. ADS population calls list APIs before firmware upload. CT G2H event processing calls `xe_guc_capture_process()` when GuC reports state-capture data. Devcoredump paths search for matching nodes, fall back to manual capture when needed, print snapshots, and release matched nodes.

## Dependencies

It includes GuC capture and scheduler ABI headers plus `xe_guc.h`, and forward-declares queue, GuC, engine, and snapshot structures. Conversion helpers depend on GuC class constants and `xe_engine_class_to_guc_class()`.

## Integration Points

This header is the bridge between GuC firmware capture support and host-side ADS, CT, engine timeout, and devcoredump code. It hides descriptor table details while exposing enough list metadata for ADS construction.

## Risks

Class mapping must match GuC firmware expectations. Render and compute intentionally share one capture class, while some classes are passed through directly. Invalid classes warn and return `GUC_CAPTURE_LIST_CLASS_MAX`; callers must treat that as invalid rather than indexing arrays unchecked.

## Test/Build Signals

Build checks ensure prototypes and enum types match implementation and ABI headers. Runtime checks are indirect through successful ADS capture-list population and devcoredump capture output for render/compute, video, blitter, and GSC classes.
