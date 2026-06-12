# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_guc_capture.h

## Purpose
`intel_guc_capture.h` declares the GuC error-capture interface used by ADS setup, GuC notification handling, and i915 error-state reporting.

## Important APIs/Data Structures
The header forward-declares `intel_guc`, `intel_gt`, `intel_context`, `intel_engine_cs`, `intel_engine_coredump`, and `drm_i915_error_state_buf`. It exports initialization/destruction (`intel_guc_capture_init()`, `intel_guc_capture_destroy()`), ADS list access (`intel_guc_capture_getlistsize()`, `intel_guc_capture_getlist()`, `intel_guc_capture_getnullheader()`), notification processing (`intel_guc_capture_process()`), coredump matching (`intel_guc_capture_is_matching_engine()`, `intel_guc_capture_get_matching_node()`), printing, and node return (`intel_guc_capture_free_node()`).

## Control Flow
The header itself has no runtime control flow. Its declarations define a sequence where GuC capture state is initialized, ADS queries register lists, CT/G2H capture events trigger processing, coredump code asks for matching nodes, error output prints them, and teardown returns/free nodes.

## Dependencies
It includes only `<linux/types.h>` and relies on forward declarations to avoid pulling the large GT, context, and error-state headers into every user.

## Integration Points
Callers include GuC ADS code for list materialization, GuC CT message processing for capture events, and i915 GPU error/coredump code for matching and printing captured state.

## Risks
The header exposes raw `void **outptr` buffers for ADS list data, so ownership and cache lifetime remain implicit in the implementation. Matching helpers require valid GT/context/engine objects and are only meaningful when GuC capture was initialized.

## Test/Build Signals
Compilation validates prototype consistency between capture implementation and callers. Runtime validation is indirect through GuC ADS setup success, capture notification handling, and coredump output containing GuC capture sections.
