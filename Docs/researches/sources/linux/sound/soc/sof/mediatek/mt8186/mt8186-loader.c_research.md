# Research: sources/linux/sound/soc/sof/mediatek/mt8186/mt8186-loader.c

## Purpose
This file implements MT8186 HIFIxDSP boot and shutdown register sequences. It programs the boot vector, mailbox IRQ enable, reset bits, and RUNSTALL state used to start or stop the DSP core.

## Important APIs/Data Structures
Public functions are `mt8186_sof_hifixdsp_boot_sequence()` and `mt8186_sof_hifixdsp_shutdown()`. They use MT8186 register and bit definitions such as `ADSP_HIFI_IO_CONFIG`, `RUNSTALL`, `ADSP_MBOX_IRQ_EN`, `ADSP_ALTVEC_C0`, `ADSP_ALTVECSEL`, and `ADSP_CFGREG_SW_RSTN`.

## Control Flow
Boot sets RUNSTALL, enables mailbox IRQs 0 and 1, writes the alternate reset vector and vector select, asserts core/debug reset, delays one microsecond, releases reset, and clears RUNSTALL to start execution. Shutdown sets RUNSTALL and asserts reset bits.

## Dependencies
It depends on SOF register update/write wrappers from `ops.h`, MT8186 register definitions, and a valid boot address supplied by `mt8186_run()`.

## Integration Points
`mt8186_run()` calls the boot sequence with the DSP-view SRAM base. Suspend/remove/shutdown paths call the shutdown sequence before powering down SRAM or clocks.

## Risks
Reset polarity and RUNSTALL ordering are hardware-specific; reordering can prevent firmware boot or leave the core running during power-down. Mailbox IRQ mask only enables mailbox 0 and 1, matching expected IPC channels.

## Test/Build Signals
Runtime signals include firmware-ready after boot, no boot timeout, and clean suspend/remove without DSP still running. Build signal is resolution of loader symbols into `snd-sof-mt8186`.
