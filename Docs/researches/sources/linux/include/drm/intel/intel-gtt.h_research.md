# Research: sources/linux/include/drm/intel/intel-gtt.h

## Purpose
Declares the legacy Intel GMCH GTT/AGP bridge interface used for chipset graphics translation table setup and flushing.

## Important APIs/Data Structures
APIs include `intel_gmch_probe`, `intel_gmch_remove`, `intel_gmch_enable_gtt`, `intel_gmch_gtt_flush`, `intel_gmch_gtt_insert_page`, `intel_gmch_gtt_insert_sg_entries`, and `intel_gmch_gtt_clear_range`. Constants define AGP memory types including cached GFDT memory.

## Control Flow
The expected flow is probe the PCI/AGP bridge, enable the GTT, insert page or scatter-gather entries into a selected range, flush the GTT, clear ranges during teardown, and remove bridge state.

## Dependencies
Depends on forward declarations for AGP bridge, PCI device, and scatter-gather table types.

## Integration Points
Integrates old Intel integrated graphics memory management with DRM drivers that need to program the shared GMCH GTT rather than a modern per-GPU GGTT abstraction.

## Risks
Entry ranges must be bounded and flushed after updates. The legacy AGP/GTT interface is hardware-specific and can corrupt graphics address translation if page counts or cache types are wrong.

## Test/Build Signals
Build signals are availability of the GMCH implementation. Runtime signals include successful bridge probe, GTT enablement, correct mapping of inserted pages, and absence of GPU faults after flush.
