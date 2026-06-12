# Research: sources/linux/drivers/gpu/drm/qxl/qxl_ioctl.c

## Purpose
This file implements QXL-specific DRM ioctls for userspace buffer allocation, mapping, command submission, update-area notification, parameter queries, client capabilities, and surface allocation.

## Important APIs/data structures
- `qxl_alloc_ioctl()` creates VRAM GEM objects.
- `qxl_map_ioctl()` returns TTM mmap offsets.
- `struct qxl_reloc_info`, `apply_reloc()`, and `apply_surf_reloc()` process BO and surface relocations.
- `qxl_execbuffer_ioctl()` copies user commands and submits drawable releases.
- `qxl_update_area_ioctl()` validates an update rectangle and calls `qxl_io_update_area()`.
- `qxl_getparam_ioctl()`, `qxl_clientcap_ioctl()`, and `qxl_alloc_surf_ioctl()` expose device properties and surface allocation.

## Control flow
Execbuffer processing copies each user command, accepts only draw commands, allocates a release BO, copies command bytes behind release info, gathers relocation BOs, reserves and validates all BOs, applies relocations, fences buffer objects, and pushes the command ring release. Other ioctls directly allocate, map, validate update rectangles, or query ROM-backed values.

## Dependencies
The file depends on Linux uaccess, PCI revision checks, DRM GEM lookup and mmap offsets, QXL GEM creation, BO reservation and validation, release helpers, physical address calculation, and QXL command submission.

## Integration points
`qxl_drv.c` publishes these handlers in the DRM ioctl table. The handlers interact with `qxl_gem.c`, `qxl_object.c`, `qxl_release.c`, and `qxl_cmd.c`.

## Risks
Execbuffer accepts only draw commands despite enum cases for other command types. Command size is capped to one page minus release info. Surface allocation size uses arithmetic without explicit overflow checks. Error paths around release reservation and command copy must preserve references and reservations.

## Test/build signals
Userspace should be able to allocate/map BOs, submit draw execbuffers with BO and surface relocations, issue valid update areas, query `NUM_SURFACES` and `MAX_RELOCS`, and receive `-ENOSYS` for unsupported client capabilities.
