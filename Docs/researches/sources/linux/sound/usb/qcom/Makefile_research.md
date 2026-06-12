# Research: sources/linux/sound/usb/qcom/Makefile

## Purpose
This Makefile builds the Qualcomm USB audio offload support object for the USB audio subsystem when `CONFIG_SND_USB_AUDIO_QMI` is enabled.

## Important APIs/Data Structures
The composite object is `snd-usb-audio-qmi.o`. It is composed from `usb_audio_qmi_v01.o`, `qc_audio_offload.o`, and `mixer_usb_offload.o`. The final object is added to `obj-*` through `obj-$(CONFIG_SND_USB_AUDIO_QMI)`.

## Control Flow
Kbuild first accumulates the per-module object list in `snd-usb-audio-qmi-y`, then emits the composite module/built-in object only when the configuration symbol evaluates to enabled.

## Dependencies
The build depends on the Kconfig symbol `CONFIG_SND_USB_AUDIO_QMI` and on the three source files in this directory compiling against the kernel USB, ALSA, SoC USB, QMI, IOMMU, and xHCI sideband headers they include.

## Integration Points
The resulting object provides the auxiliary driver and QMI service in `qc_audio_offload.c`, QMI encoding tables in `usb_audio_qmi_v01.c`, and route mixer controls in `mixer_usb_offload.c`. It integrates with the larger `sound/usb` build through the parent Kbuild.

## Risks
All three objects are linked as one unit, so a missing dependency in any file disables the whole QMI offload object. Build ordering matters because `qc_audio_offload.o` references QMI element arrays from `usb_audio_qmi_v01.o` and route-control creation from `mixer_usb_offload.o`.

## Test/Build Signals
The direct build signal is that enabling `CONFIG_SND_USB_AUDIO_QMI` produces `snd-usb-audio-qmi.o` without unresolved symbols. Disabling the symbol should omit this object entirely.
