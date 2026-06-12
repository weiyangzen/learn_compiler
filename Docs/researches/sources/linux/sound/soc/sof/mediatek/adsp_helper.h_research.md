# Research: sources/linux/sound/soc/sof/mediatek/adsp_helper.h

## Purpose
Defines shared MediaTek ADSP private state and memory/resource descriptors used by the SoC-specific SOF drivers.

## Important APIs/Data Structures
`struct mtk_adsp_chip_info` stores physical/virtual SRAM, DRAM, config, secure, and bus register mappings plus boot/remap metadata. `struct adsp_priv` stores the Linux device, `snd_sof_dev`, MTK IPC handle, child IPC platform device, clock array, address conversion callbacks, and private extension storage.

## Control Flow
This header has no runtime flow; platform probe functions allocate and populate these structures before installing them in `sdev->pdata->hw_pdata`.

## Dependencies
Depends on `<linux/firmware/mediatek/mtk-adsp-ipc.h>` for the IPC handle type and on SOF/clock/platform types included by users.

## Integration Points
MT8186, MT8195, and common ADSP helpers all cast `sdev->pdata->hw_pdata` to `struct adsp_priv` and use its `dsp_ipc`, `adsp`, and `clk` fields.

## Risks
The structure is shared implicitly across compilation units with no accessor layer; field initialization order in platform probe is important. Incorrect BAR/memory population can break firmware load, mailbox IO, and panic dumps.

## Test/Build Signals
Compile signals include all MediaTek SOF objects agreeing on the struct definitions. Runtime validation comes from probe resource mapping, clock init, IPC child-device setup, and firmware mailbox operation.
