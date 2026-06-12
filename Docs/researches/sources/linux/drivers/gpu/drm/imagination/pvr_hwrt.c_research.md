# Research: sources/linux/drivers/gpu/drm/imagination/pvr_hwrt.c

## Purpose
`pvr_hwrt.c` implements hardware render-target dataset creation and teardown. It builds common and per-render-target firmware structures, validates and holds free-list references, computes tiling/MSAA register values, and wires HWRT data to firmware-visible free lists.

## Important APIs/data structures
Exported APIs are `pvr_hwrt_dataset_create()`, `pvr_destroy_hwrt_datasets_for_file()`, and `pvr_hwrt_dataset_put()`. Internals use `struct pvr_hwrt_dataset`, `struct pvr_hwrt_data`, `struct pvr_rt_mtile_info`, `rogue_fwif_hwrtdata_common`, `rogue_fwif_hwrtdata`, and `rogue_fwif_rta_ctl`.

## Control flow
Creation allocates the dataset, looks up both free lists from per-file handles, checks the local free list against the minimum page requirement, computes tile/macrotile/MSAA/common render-target values from UAPI arguments and device features, creates a common firmware object, creates two per-RT firmware objects, optionally creates shadow render-target cache and renders accumulation array objects for layered render targets, links each HWRT data object to the first free list, and initializes the dataset refcount. Release sends firmware cleanup for each HWRT data object, removes free-list links, destroys per-RT and common firmware objects, drops free-list references, and frees the dataset.

## Dependencies
The file depends on free-list lookup/lifetime APIs, firmware object allocation and cleanup, GEM conversion through firmware objects, Rogue client register definitions, FWIF structures, device feature queries, xarray cleanup patterns, and UAPI HWRT dataset arguments.

## Integration points
Geometry and fragment jobs look up `pvr_hwrt_data` by dataset handle and index, then embed its firmware address into FW commands. Free-list reconstruction uses the HWRT links added here to reset render-target state after HWR. Per-file cleanup erases HWRT handles and drops initial references.

## Risks
Render-target calculations depend on hardware feature values such as tile size, ISP samples per pixel, and simple parameter format version; incorrect values generate invalid firmware/register state. The code assumes two RTDATAs, one geometry data, and two free lists through static assertions. Free-list links are added only to `free_lists[0]`, so changing FWIF free-list semantics needs coordinated changes. Cleanup warnings from `pvr_fw_structure_cleanup()` can indicate firmware still owns HWRT state.

## Test/build signals
Build signals include FWIF array-size static assertions and Rogue register macro availability. Runtime signals include successful HWRT dataset ioctl creation, rejection when the local free list is too small, valid geometry/fragment job submission against HWRT data, and clean release without firmware cleanup or free-list list warnings.
