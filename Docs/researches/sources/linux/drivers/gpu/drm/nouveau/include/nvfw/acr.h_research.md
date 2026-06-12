# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvfw/acr.h

## Purpose
- Defines firmware ABI structures for NVIDIA ACR/WPR and light-secure firmware metadata.
- Describes write-protected region headers, LSB headers, signatures, dependency maps, and ACR descriptor layouts consumed by Nouveau firmware-loading code.

## Important APIs/Data Structures
- Key structures include `wpr_header`, `wpr_header_v1`, `wpr_generic_header`, `wpr_header_v2`, `lsf_signature`, `lsf_signature_v1`, `lsb_header_tail`, `lsb_header`, `lsb_header_v1`, `lsb_header_v2`, `flcn_acr_desc`, and `flcn_acr_desc_v1`.
- Status and identifier macros encode firmware validation, bootstrap, revocation, and generic-header record types.
- Dump helpers are declared for each major layout so firmware parsers can log decoded state through `struct nvkm_subdev`.

## Control Flow
- This header has no executable control flow.
- Parser/loader code reads binary firmware blobs into these layouts, validates offsets/sizes/status fields, and may call dump helpers for diagnostics.

## Dependencies
- Depends on Nouveau's `struct nvkm_subdev`, fixed-width integer types, alignment attributes, and the HS firmware structures nested in `lsb_header_v2`.
- The declarations are tightly coupled to NVIDIA firmware binary layout rather than Linux-internal memory ownership.

## Integration Points
- Integrates ACR firmware packaging with falcon bootstrapping and WPR setup code.
- The LSB tail fields map bootloader, application code/data, monitor, manifest, and overlay signature locations for later loading.

## Risks
- Layout drift is high risk: many structures are binary ABI records and some contain large fixed-size signature/key arrays.
- Offsets and sizes are trusted enough to drive firmware copies, so parser callers must validate blob bounds.
- Multiple versions coexist; using the wrong version can misinterpret security metadata or bootstrap status.

## Test/Build Signals
- Build success validates structure declarations and dump helper prototypes.
- Runtime signals are successful firmware parsing, useful dump output, WPR initialization, ACR bootstrap completion, and clear errors for validation or revocation failures.
