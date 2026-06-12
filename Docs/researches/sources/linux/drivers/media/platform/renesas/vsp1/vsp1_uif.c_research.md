# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_uif.c

## Purpose
`vsp1_uif.c` implements the User Logic Interface statistics entity, including crop selection, stream-time DISCOM register programming, CRC readback, and an R-Car M3-W coordinate quirk.

## Important APIs/Data Structures
Public APIs are `vsp1_uif_create()` and `vsp1_uif_get_crc()`. The entity supports ARGB, AHSV, and AYUV media bus codes. Pad operations include format enumeration/get/set through generic helpers plus custom crop get/set. `uif_configure_stream()` writes DISCOM selection, crop position/size, and compare enable registers. `vsp1_r8a7796[]` identifies the SoC requiring halved horizontal coordinates.

## Control Flow
Crop get returns bounds/default based on the sink format or the active crop. Crop set validates sink-pad crop requests, clamps left/top inside the frame, and clamps width/height to at least 4 pixels and at most the remaining frame. Stream configuration reads the crop, applies the M3-W horizontal scaling quirk if set, and writes DISCOM measurement registers through the display list. CRC readback is direct MMIO from `VI6_UIF_DISCOM_DOCMCCRCR`.

## Dependencies
The file depends on VSP1 entity helpers, V4L2 subdev state, media entity types, display-list writes, `soc_device_match()`, and UIF register macros.

## Integration Points
The UIF entity plugs into VSP1 media graphs as a statistics block. Consumers can call `vsp1_uif_get_crc()` after hardware processing. Pipeline configuration invokes `uif_configure_stream()` through the entity operations table.

## Risks
Crop clamping uses unsigned arithmetic against current format dimensions; the entity minimum size must remain compatible with generic format limits. The M3-W quirk is SoC-match based and affects only horizontal register values. Direct CRC reads require the block to have produced valid data.

## Test/Build Signals
Build with sysfs SoC matching and VSP1 media support. Runtime checks should validate crop ioctls, CRC changes for different regions, correct behavior on r8a7796, and successful statistics entity registration.
