# Research: sources/linux/drivers/media/i2c/adv748x/adv748x-afe.c

## Purpose
`adv748x-afe.c` implements the analog front-end and standard-definition processor subdevice for ADV748x receivers. It handles analog input selection, TV-standard programming and autodetection, signal status, picture controls, test patterns, source-pad format reporting, and streaming through the selected CSI-2 transmitter.

## Important APIs/data structures
The file operates on `struct adv748x_afe` from `adv748x.h`, which stores media pads, control handler, subdev, current format inputs, selected CSI-2 transmitter, streaming state, current norm, and input. It uses the shared `struct adv748x_state` mutex and SDP register access macros such as `sdp_read()`, `sdp_write()`, and `sdp_clrset()`.

V4L2 video ops include `g_std`, `s_std`, `querystd`, `g_tvnorms`, `g_input_status`, and `s_stream`. Pad ops expose one source format, `MEDIA_BUS_FMT_UYVY8_1X16`, with field-alternate SD dimensions. Controls include brightness, contrast, saturation, hue, and `V4L2_CID_TEST_PATTERN`.

## Control flow
`adv748x_afe_init()` initializes defaults, creates the AFE subdev with `MEDIA_ENT_F_ATV_DECODER`, chooses the first enabled analog endpoint as default input, configures eight sink pads plus one source pad, initializes controls, and leaves registration to CSI-2 link registration flow.

`adv748x_afe_s_std()` converts a V4L2 standard to the SDP video-select field and stores it. `adv748x_afe_querystd()` refuses while streaming, switches to autodetect, waits, reads the read-only status map, then restores the previous standard. `adv748x_afe_s_stream()` selects the input when enabling, powers the linked CSI-2 transmitter with `adv748x_tx_power()`, records streaming state, and logs whether a signal is detected.

Format flow only makes sense on the source pad. Active `get_fmt` computes 720x240 or 720x288 field height depending on norm and propagates a fixed 14.318180 MHz pixel rate to the remote CSI-2 subdevice.

## Dependencies
This file depends on shared ADV748x core state and register macros from `adv748x.h`, V4L2 subdev/control APIs, media entity pads, mutex locking, and the CSI-2 helper `adv748x_csi2_set_pixelrate()`. Hardware initialization for the AFE register block occurs in `adv748x-core.c`, not here.

## Integration points
The AFE is enabled when device-tree endpoints exist on AIN0 through AIN7. It links internally to TXA and/or TXB through `adv748x-csi2.c`. The AFE source pad feeds CSI-2 sink pads, while analog input pads model the eight external analog inputs.

## Risks
`adv748x_afe_s_stream()` assumes `afe->tx` is set by media link setup; enabling streaming without a valid link can fail through transmitter access. The read-only SDP status requires switching map selection before reading, so unrelated SDP accesses must preserve expectations. Autodetect modifies active standard selection and must remain blocked during streaming. Pixel rate is a fixed calculation based on clock assumptions and should match board clocking.

## Test/build signals
Build with ADV748x enabled. Runtime validation should cover analog endpoint parsing, media pad creation, AFE-to-TX links, `querystd()` when idle, `-EBUSY` while streaming, signal status, test pattern control, and CSI-2 output with the propagated pixel rate.
