# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/nvfw/acr.c

## Purpose
- Dumps ACR firmware metadata structures such as WPR headers, LSB headers, loader configuration, and ACR descriptors for trace/debug validation.
- This report is scoped to the listed source file and its directly visible declarations, data, and build entries.

## Important APIs/Data Structures
- Important functions include `wpr_header_dump`, `wpr_header_v1_dump`, `wpr_generic_header_dump`, `wpr_header_v2_dump`, `lsb_header_v2_dump`, `lsb_header_tail_dump`, `lsb_header_dump`, `lsb_header_v1_dump`, `flcn_acr_desc_dump`, `flcn_acr_desc_v1_dump`.

## Control Flow
- Parser entry points validate magic/version fields, dump important fields through NVKM logging, and return typed pointers into the firmware blob.
- Callers chain these helpers before constructing Falcon or ACR load descriptors.

## Dependencies
- Includes `core/subdev.h`, `nvfw/acr.h`.
- Relies on firmware-structure definitions from `nvfw/*` headers and NVKM subdev logging for dump output.

## Integration Points
- Consumed by Falcon firmware and ACR low-secure/high-secure loading paths to validate offsets and interpret signed firmware blobs.
- Dump helpers use NVKM subdev logging so malformed firmware metadata is visible during driver bring-up.

## Risks
- Firmware parsers trust offsets into externally loaded blobs after signature/version checks; bounds mistakes can corrupt load metadata.
- Structure-version drift is easy because several header revisions share similar fields with different offsets.

## Test/Build Signals
- Build signals are parser/dump symbols resolving for ACR and Falcon firmware code.
- Runtime signals include trace dumps for parsed firmware headers and early failure logs when descriptor versions or offsets are invalid.
