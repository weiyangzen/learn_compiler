# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_huc_fw.h

## Purpose

This header declares HuC firmware-specific helpers for loading, authenticating, uploading, and parsing HuC firmware binaries. It separates HuC firmware operations from the broader HuC state and authentication policy API.

## Important APIs/Data Structures

The declared functions are `intel_huc_fw_load_and_auth_via_gsc`, `intel_huc_fw_auth_via_gsccs`, `intel_huc_fw_upload`, and `intel_huc_fw_get_binary_info`. The header forward-declares `struct intel_huc` and `struct intel_uc_fw`, and includes `<linux/types.h>` for `size_t`.

## Control Flow

Callers use `intel_huc_fw_get_binary_info` during firmware fetch/selection to interpret GSC-enabled HuC binaries. Hardware init then chooses between `intel_huc_fw_upload` for DMA loading, `intel_huc_fw_load_and_auth_via_gsc` for GSC/PXP loading, or `intel_huc_fw_auth_via_gsccs` for GSC command-streamer authentication after DMA transfer.

## Dependencies

The header intentionally avoids concrete includes beyond Linux types. The implementation supplies dependencies on GSC, PXP, generic uC firmware, and HuC state definitions.

## Integration Points

`intel_huc.h` includes this header so HuC core declarations can expose firmware helper usage. `intel_huc.c`, `intel_huc_fw.c`, and generic uC firmware selection paths rely on these prototypes.

## Risks

The API names encode distinct platform flows; using the wrong helper for a platform mode returns errors such as `-ENODEV` or can skip needed authentication. The parser API receives raw firmware bytes, so callers must pass the exact fetched blob and size.

## Test/Build Signals

Build validation is prototype consistency with `intel_huc_fw.c`. Runtime validation is platform-specific HuC firmware loading: DMA upload, DG2 GSC/PXP load, MTL two-step DMA plus GSCCS authentication, and GSC-enabled binary parse logs.
