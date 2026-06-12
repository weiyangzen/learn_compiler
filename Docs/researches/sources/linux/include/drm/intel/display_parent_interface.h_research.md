# Research: sources/linux/include/drm/intel/display_parent_interface.h

## Purpose
Defines the service table that an Intel parent/core graphics driver provides to the shared display driver. It isolates display code from i915/xe internals while exposing buffer-object, DPT, DSB, HDCP, initial-plane, IRQ, overlay, power, stolen-memory, and VMA services.

## Important APIs/Data Structures
Important data structures are the grouped callback tables `intel_display_bo_interface`, `intel_display_dpt_interface`, `intel_display_dsb_interface`, `intel_display_frontbuffer_interface`, `intel_display_hdcp_interface`, `intel_display_initial_plane_interface`, `intel_display_irq_interface`, `intel_display_overlay_interface`, `intel_display_panic_interface`, `intel_display_pc8_interface`, `intel_display_pcode_interface`, `intel_display_rpm_interface`, `intel_display_rps_interface`, `intel_display_stolen_interface`, and `intel_display_vma_interface`, all collected in `struct intel_display_parent_interface`.

## Control Flow
The display driver receives a populated `intel_display_parent_interface` at probe time, then calls through the relevant sub-interface when it needs parent-owned operations such as framebuffer lookup, DSB buffer IO, runtime PM wakerefs, stolen-memory allocation, or pcode mailbox requests.

## Dependencies
Depends on forward declarations for DRM, GEM, framebuffer, plane, VMA, stolen-node, HDCP GSC, panic, scanout, dma-fence, ref-tracker, and seq/vma types. This header intentionally avoids including full parent-driver private definitions.

## Integration Points
This is the main boundary between shared Intel display and parent GPU drivers. Optional pointers allow feature differences such as DPT, overlay, PC8, RPS, VMA fence IDs, and generic capability probes.

## Risks
All non-optional callbacks must be initialized and callable. A missing required function pointer will become a runtime NULL call, while mismatched lifetime rules around BOs, wakerefs, stolen nodes, and DSB buffers can create leaks or use-after-free bugs.

## Test/Build Signals
Build signals include prototype mismatches when parent implementations fill the table. Runtime signals include successful display probe, framebuffer creation, RPM assertion checks, pcode operations, and absence of NULL-callback failures on optional feature paths.
