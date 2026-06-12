# Research: sources/linux/drivers/gpu/drm/imagination/pvr_fw.c

## Purpose
`pvr_fw.c` is the core firmware lifecycle and firmware-memory manager. It validates firmware metadata, initializes device feature information, allocates and maps firmware code/data and FWIF structures, starts/stops firmware through helper modules, sends cleanup requests, and manages reset-time reinitialization of all firmware objects.

## Important APIs/data structures
Major exported APIs include `pvr_fw_validate_init_device_info()`, `pvr_fw_init()`, `pvr_fw_fini()`, `pvr_wait_for_fw_boot()`, `pvr_fw_heap_info_init()`, `pvr_fw_find_layout_entry()`, `pvr_fw_find_mmu_segment()`, `pvr_fw_structure_cleanup()`, firmware-object creation helpers, address helpers, `pvr_fw_mts_schedule()`, and `pvr_fw_hard_reset()`. Core state lives in `struct pvr_fw_device`, `struct pvr_fw_mem`, `struct pvr_fw_object`, and the processor operation table `struct pvr_fw_defs`.

## Control flow
Initialization selects processor ops from `processor_type`, calls processor-specific init to size the firmware heap, initializes `drm_mm`, processes the firmware image into code/data/coremem objects, initializes KCCB/FWCCB and return slots, creates global FWIF structures, starts the processor, and waits for `firmware_started`. Firmware image processing parses layout entries, allocates code at firmware heap offset zero, optionally allocates data at the fixed private-data address, copies processed image sections into firmware objects, and creates the connection-control object in config space. Shutdown reverses global structure, CCB, firmware image, heap, and processor init. Hard reset zeroes and re-runs init callbacks for tracked firmware objects unless `PVR_BO_FW_NO_CLEAR_ON_RESET` is set, then restores copied code/data images.

## Dependencies
The file depends on firmware loading metadata from `pvr_fw_info.h`, processor definitions from META/MIPS/RISCV files, GEM allocation and CPU mapping, VM mapping through processor ops, CCB/KCCB/FWCCB helpers, power/reset synchronization, Rogue FWIF layouts, DRM managed mutexes and `drm_mm`, and Linux firmware/clock APIs.

## Integration points
Probe code must call firmware validation before querying device features. CCB setup and all later firmware-submitted objects rely on `pvr_fw_object_create*()` to allocate protected GEM memory and map it into firmware address space. Contexts, free lists, HWRTs, tracing, and sync objects use the cleanup and address helpers. Reset handling uses the firmware-object list to reinitialize all live FW-owned objects.

## Risks
Firmware validation is security-sensitive because layout entries drive host memory writes during loader processing. Firmware object creation inserts objects into a global list only after mapping and initialization; error paths rely on `pvr_fw_object_destroy()` tolerating partially initialized objects. `pvr_wait_for_fw_boot()` is a busy wait until timeout, so boot failures can stall probe for the full timeout. Cleanup requests must run under `reset_sem` and `drm_dev_enter()` or they can race device removal/loss. Fixed firmware heap offsets in config space make object sizes and heap layout assumptions important.

## Test/build signals
Build signals include complete FWIF type coverage, processor op table linkage, and `drm_mm` API compatibility. Runtime signals include firmware version/GPU-ID validation messages, successful KCCB/FWCCB initialization, `firmware_started` before the 5 second timeout, no leaked firmware objects at `pvr_fw_fini()`, and successful hard reset reinitialization without lost-device errors.
