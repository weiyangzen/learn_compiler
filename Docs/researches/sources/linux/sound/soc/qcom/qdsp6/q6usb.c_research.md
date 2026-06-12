# Research: sources/linux/sound/soc/qcom/qdsp6/q6usb.c

## Purpose

`q6usb.c` implements the QDSP6 USB playback backend DAI for USB audio offload. It registers a USB RX backend, tracks connected USB audio devices, reports USB jack state, exposes route information to ASoC USB helpers, and notifies the DSP which USB PCM endpoint is offloaded.

## Important APIs/Data Structures

- `struct q6usb_port_data` stores the auxiliary offload device, `q6afe_usb_cfg`, `snd_soc_usb` port, optional jack, offload private data, mutex, and connected device list.
- `q6usb_hw_params()` validates supported USB formats and sends USB device parameters to the AFE port.
- `q6usb_update_offload_route()` reports card or PCM route indexes for userspace controls.
- `q6usb_alsa_connection_cb()` tracks USB device connect/disconnect and updates jack state.
- `q6usb_be_dais[]` defines the `USB_RX_BE` playback DAI.

## Control Flow

Platform probe reads `qcom,usb-audio-intr-idx`, optionally extracts the IOMMU stream ID, initializes state, and registers the ASoC component. Component probe creates the Qualcomm USB offload auxiliary device, allocates an ASoC USB port, installs connection and route callbacks, and registers the port. During `hw_params`, the newest connected USB device is selected, its format is checked, the `USB_RX` AFE port is acquired, and the selected card/PCM endpoint is sent to DSP firmware.

## Dependencies

The driver depends on ASoC USB support, auxiliary bus, IOMMU/domain discovery, Q6AFE USB parameter APIs, DAPM, jack reporting, and DT compatible `qcom,q6usb`.

## Integration Points

Machine drivers route USB playback through `USB_RX`. `usb_offload_utils.c` helps machine drivers connect jacks to this component. The auxiliary device links to the lower Qualcomm USB offload implementation.

## Risks

Only playback is supported; capture route requests return `-ENODEV`. Active device selection uses the last connected USB device. DAPM route discovery is string-based around `MultiMedia*` and `USB Mixer`, so topology naming must match.

## Test/Build Signals

Build requires `CONFIG_SND_SOC_USB`-style APIs and Q6AFE symbols. Runtime signals include a registered `USB_RX_BE` DAI, USB jack reports on connect/disconnect, offload route controls returning nonnegative indexes, and successful `afe_port_send_usb_dev_param()` during USB playback setup.
