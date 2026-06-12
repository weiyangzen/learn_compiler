# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/disp.h

## Purpose
Collects r535 display RM control command IDs, bitfields, notification payloads, and channel allocation parameters used by Nouveau display-over-GSP paths.

## Important APIs/data structures
Important payloads include display static info, supported/connect/active display queries, connector/OR/DFP data, DP capabilities and link training commands, EDID, SOR assignment, backlight control, ELD/audio, DP MST topology and stream config, internal display channel pushbuffer, and DMA/PIO channel allocation structures.

## Control flow
The header has no executable flow. Runtime display code allocates the relevant payload, fills display IDs, head/SOR/link fields, and sends RM controls through the generic control envelope.

## Dependencies
Depends on `nvrm/nvtypes.h` and on Nouveau bitfield helpers at call sites. The listed `r570/disp.c` consumes these definitions.

## Integration points
`r570_disp` uses static-info, supported/connect/active, backlight, DP caps/indexed rates, channel pushbuffer, and DMA channel allocation definitions from this header. GSP event code uses hotplug/DP IRQ notification structures.

## Risks
Display control structures are broad and firmware-version-sensitive. Bitfield encodings for DP rates, lane data, audio, and SOR assignment must match RM exactly. Some duplicate macro definitions appear in the excerpt, so include-order conflicts should be watched.

## Test/build signals
Build signals are successful display adapter compilation. Runtime signals include correct connector masks, active display IDs, DP link capability translation, backlight get/set behavior, and successful DMA display channel allocation.
