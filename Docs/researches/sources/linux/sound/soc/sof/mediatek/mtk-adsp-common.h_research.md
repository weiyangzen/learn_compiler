# Research: sources/linux/sound/soc/sof/mediatek/mtk-adsp-common.h

## Purpose
Declares common MediaTek ADSP helper APIs and panic dump constants.

## Important APIs/Data Structures
Defines `EXCEPT_MAX_HDR_SIZE`, `MTK_ADSP_STACK_DUMP_SIZE`, and prototypes for dump, IPC send/reply/request, BAR mapping, PCM hw_params, and PCM pointer helpers.

## Control Flow
No executable flow; the header exposes common helper contracts to platform drivers.

## Dependencies
Uses SOF, PCM, and MTK IPC types through includers.

## Integration Points
Included by MT8186 and MT8195 platform files to fill `snd_sof_dsp_ops` and MTK IPC callbacks.

## Risks
Prototype drift from the C implementation would break platform builds. Constants constrain panic dump parsing and stack output size.

## Test/Build Signals
Build validates exported helper signatures across common and platform modules. Runtime coverage comes from IPC and panic paths.
