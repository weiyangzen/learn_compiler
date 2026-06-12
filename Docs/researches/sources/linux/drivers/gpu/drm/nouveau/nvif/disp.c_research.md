# Research: sources/linux/drivers/gpu/drm/nouveau/nvif/disp.c

## Purpose
Constructs NVIF display objects by selecting the best supported display class and caching connector/output/head masks.

## Important APIs/data structures
Exports `nvif_disp_ctor()` and `nvif_disp_dtor()`. Uses a static display class preference table spanning Blackwell through G82 and `struct nvif_disp_v0` return masks.

## Control flow
Constructor resolves either a requested class or the first supported class via `nvif_mclass()`, creates the display object, logs masks, and stores `conn_mask`, `outp_mask`, and `head_mask`. Destructor destroys the object.

## Dependencies
Depends on NVIF device/object helpers, class IDs, display interface `if0010`, and logging macros.

## Integration points
Display enumeration code uses these masks to construct connector, output, and head objects.

## Risks
Class table ordering controls feature selection; missing a newer class can force older interfaces or fail display init. Mask values are trusted by later probing loops.

## Test/build signals
Runtime display bring-up should show selected class and nonzero masks on supported GPUs. Build checks class-ID availability.
