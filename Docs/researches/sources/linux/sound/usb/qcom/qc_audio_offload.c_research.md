# Research: sources/linux/sound/usb/qcom/qc_audio_offload.c

## Purpose
This file implements Qualcomm USB audio offload support as an auxiliary driver and QMI service. It lets an external audio DSP request USB playback stream enable/disable, maps xHCI transfer/event resources into the DSP IOMMU domain, coordinates USB audio endpoint setup through the normal USB audio PCM helpers, and notifies the SoC USB layer about offload-capable USB audio devices.

## Important APIs/Data Structures
The module registers `qc_usb_audio_offload_drv` for auxiliary device name `q6usb.qc-usb-audio-offload`. It installs `struct snd_usb_platform_ops offload_ops` with connect, disconnect, and suspend callbacks. The QMI service uses `struct qmi_handle`, `struct qmi_msg_handler uaudio_stream_req_handlers`, and `struct qmi_ops uaudio_svc_ops_options`.

Core state is split between global `struct uaudio_qmi_dev *uaudio_qdev`, `struct uaudio_qmi_svc *uaudio_svc`, and per-card `struct uaudio_dev uadev[SNDRV_CARDS]`. `struct intf_info` caches per-offloaded-interface transfer rings, buffer mappings, endpoint pipes/indices, PCM card/device/direction, and in-use state. `struct iova_info` tracks allocated IOVA ranges for transfer rings and transfer buffers.

## Control Flow
`qc_usb_audio_probe()` creates the QMI service, initializes the global offload device state and IOVA ranges, registers USB audio platform ops, and asks the USB audio core to rediscover devices. `qc_usb_audio_offload_probe()` runs for USB audio devices, filters out devices without backend private data or playback paths, registers xHCI sideband support, creates a `snd_soc_usb_device`, fills playback PCM indexes, creates offload route controls, and calls `snd_soc_usb_connect()`.

The main QMI request path is `handle_uaudio_stream_req()`. It records the client address, validates required fields and token bits, finds the requested USB substream, reserves `subs->opened` for enable requests, maps service interval to USB data interval when supplied, and either enables or disables a stream. Enable requests call `enable_audio_stream()` to run `snd_usb_hw_params()` and endpoint prepare, then `prepare_qmi_response()` to populate descriptors, xHCI transfer-ring/event-ring memory, transfer buffer memory, speed/controller data, and per-interface cleanup state. Disable requests stop/remove sideband endpoints, call `snd_usb_hw_free()`, clear `opened`, clean mappings, and drop the per-device kref.

Disconnect and suspend paths call `uaudio_send_disconnect_ind()` to send a QMI device-disconnect indication and wait for active offload users to release the device. QMI client bye/disconnect callbacks call `qmi_stop_session()`, which disables active streams and cleans device state.

## Dependencies
This file depends on Linux auxiliary bus, QMI, DMA/IOMMU, USB, xHCI sideband, USB offload, and ALSA/ASoC headers. Local dependencies include USB audio core headers `usbaudio.h`, `card.h`, `endpoint.h`, `format.h`, `helper.h`, `pcm.h`, and `power.h`, plus `mixer_usb_offload.h` and the generated QMI schema in `usb_audio_qmi_v01.h`.

## Integration Points
It integrates downward with `pcm.c` through `snd_usb_hw_params()` and `snd_usb_hw_free()`, with xHCI sideband APIs for endpoint/event-ring ownership, with the IOMMU domain from `struct q6usb_offload`, with SoC USB APIs `snd_soc_usb_connect()` and route controls, and with QMI element arrays from `usb_audio_qmi_v01.c` for wire encoding.

## Risks
The file owns global mutable state across all sound cards, guarded primarily by `qdev_mutex` and sometimes `chip->mutex`; lock ordering and temporary unlocks in `uaudio_send_disconnect_ind()` are critical. The IOVA allocator is custom and page-size based, so fragmentation, partial unmap, or size mismatches could leak or alias DSP-visible memory. Error unwinding in `prepare_qmi_response()` spans USB endpoint setup, sideband registration, IOMMU mappings, coherent buffers, and krefs, making cleanup regressions high risk. The stream token encodes card, PCM, and direction in bit fields and must be validated carefully to avoid indexing `uadev[]` incorrectly.

## Test/Build Signals
Build signals include successful compilation with `CONFIG_SND_USB_AUDIO_QMI`, QMI, ASoC USB, IOMMU, and xHCI sideband support. Runtime validation requires auxiliary-driver probe, QMI server registration for service `0x41d`, SoC USB connect/disconnect callbacks, visible offload route controls, successful stream enable responses with valid descriptor and memory fields, clean stream disable, QMI client disconnect handling, USB device disconnect during active offload, and suspend while offload is active.
