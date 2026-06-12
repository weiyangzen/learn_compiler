# Research: sources/linux/drivers/media/usb/gspca/xirlink_cit.c

## Purpose

`xirlink_cit.c` is a GSPCA subdriver for Xirlink C-IT and related IBM/RCA USB cameras. It supports several protocol generations, optional IBM NetCamera Pro handling, RCA input programming, V4L2 controls, isochronous bandwidth negotiation for one special path, frame start detection, and optional camera-button input events.

The driver is model-driven. USB id and device version select `CIT_MODEL0` through `CIT_MODEL4`, with `CIT_IBM_NETCAM_PRO` selected from a module parameter for some model 3 devices.

## Important APIs/Data Structures

`struct sd` embeds `struct gspca_dev` first and stores model-specific state: `lighting` control pointer, model id, input index, last button state, whether controls require stream restart, partial SOF match state, and SOF signature length.

Module parameters are `ibm_netcam_pro`, which forces a model 3 device down the IBM NetCamera Pro path, and `rca_input`, which enables RCA video input programming for model 3 style devices.

Mode tables are `cif_yuv_mode`, `vga_yuv_mode`, `model0_mode`, and `model2_mode`. Most use `V4L2_PIX_FMT_CIT_YYVYUY`; some model 2/4 higher resolutions use `V4L2_PIX_FMT_SGRBG8`. The advertised modes and SOF behavior differ by model in `sd_config()`.

Low-level USB access is through `cit_write_reg()` and `cit_read_reg()`, which issue vendor control transfers against 16-bit-looking camera registers. Packet helper families include `cit_send_*()`, `cit_Packet_Format1()`, `cit_PacketFormat2()`, `cit_model2_Packet1()`, `cit_model2_Packet2()`, `cit_model3_Packet1()`, `cit_model4_Packet1()`, and `cit_model4_BrightnessPacket()`.

Model-specific lifecycle functions include `cit_init_model0()`, `cit_init_ibm_netcam_pro()`, `cit_start_model0()` through `cit_start_model4()`, `cit_start_ibm_netcam_pro()`, `cit_restart_stream()`, `sd_stopN()`, and `sd_stop0()`.

The GSPCA callback tables are `sd_desc` and `sd_desc_isoc_nego`. The second table adds `.isoc_init` and `.isoc_nego` for programmable isochronous packet sizing.

## Control Flow

`sd_probe()` first validates the interface number expected for the selected model. Model 0 and 1 bind to interface 2, model 2/3/4 bind to interface 0. If a model 3 device is forced to IBM NetCamera Pro, probing uses `sd_desc_isoc_nego`; otherwise it uses `sd_desc`. Probe then calls `gspca_dev_probe2()`.

`sd_config()` stores the model, optionally remaps model 3 to `CIT_IBM_NETCAM_PRO`, selects mode tables, sets `sof_len` for models with four-byte headers, marks model 3 and IBM NetCamera Pro as needing stop/restart around control changes, and marks IBM NetCamera Pro input flags as vertically flipped.

`sd_init()` performs minimal probe-time setup. Model 0 and IBM NetCamera Pro run init sequences and then stop the camera; other models defer setup to stream start.

`sd_start()` reads the negotiated endpoint packet size, dispatches to the model-specific start routine, writes the packet size into registers `0x0106` and `0x0107`, and calls `cit_restart_stream()`. The model-specific start routines program many register sequences, mode-dependent dimensions, clock dividers, color-processing packets, SOF lengths, lighting locks, and optional RCA input data.

For IBM NetCamera Pro isochronous negotiation, `sd_isoc_init()` starts altsetting 1 at a model/resolution-dependent maximum packet size. If bandwidth negotiation fails, `sd_isoc_nego()` reduces `wMaxPacketSize` by 100 down to a minimum and retries `usb_set_interface()`.

V4L2 controls are selected in `sd_init_controls()` by model. `sd_s_ctrl()` ignores controls while not streaming; for models flagged with `stop_on_control_change`, it stops the stream, applies the requested brightness, contrast, hue, hflip, sharpness, or lighting operation, and restarts streaming.

Frame parsing uses `cit_find_sof()` and `sd_pkt_scan()`. `cit_find_sof()` maintains `sd->sof_read` across packets and searches model-specific SOF signatures based on resolution. On SOF, `sd_pkt_scan()` closes the previous frame with any pre-SOF bytes, starts a new frame, and appends the remaining packet payload.

If input support is enabled, `cit_check_button()` runs as a dequeue callback for model 3 and IBM NetCamera Pro. It reads register `0x0113`, reports `KEY_CAMERA` transitions, acknowledges presses, and `sd_stop0()` releases a stuck pressed state on shutdown.

## Dependencies

The file includes `<linux/input.h>` and `gspca.h`. It depends on Linux USB control transfers, USB interface and altsetting descriptors, GSPCA stream lifecycle and frame assembly, V4L2 controls and input-device plumbing, and optional power-management callbacks.

The protocol relies on numerous hardware register sequences recovered from older drivers and Windows traces. It also relies on the custom `V4L2_PIX_FMT_CIT_YYVYUY` format being understood by userspace or conversion tools.

## Integration Points

USB id matching uses `USB_DEVICE_VER()` so both vendor/product and device version select the model. `driver_info` is the model selector consumed by `sd_probe()` and `sd_config()`.

GSPCA integration is through `sd_desc` callback tables. `sd_desc_isoc_nego` is selected only for the IBM NetCamera Pro parameter path and changes bandwidth negotiation behavior before stream start.

V4L2 integration includes per-model control exposure and optional input status flags. `sd->lighting` is grabbed while model 2 streaming prevents live lighting changes.

Input integration is conditional on `CONFIG_INPUT`. When enabled, `.dq_callback` polls the hardware button and `.other_input` tells GSPCA that the subdriver provides an input event source.

RCA input is controlled by a module parameter and the `rca_initdata` register table in model 3 and IBM NetCamera Pro start paths.

## Risks

The code is dominated by model-specific magic register scripts. Many comments mark behavior as test-only, uncertain, or inherited from older ibmcam logic. Reordering or deduplicating apparently similar sequences can break only one camera generation.

Model selection can be ambiguous for model 3 versus IBM NetCamera Pro. The module parameter changes initialization, modes, input flags, and isochronous negotiation, so incorrect configuration can produce failed starts or bad images.

SOF detection is heuristic and partially stateful across packets. Model 2 and 4 use a short `00 ff` signature with a comment noting possible false positives. Wrong `sof_len` values, especially the unusual 10-byte setting for some 176x144 paths, can corrupt frame boundaries.

Control changes on model 3 style devices stop and restart streaming. Failures in either step can leave the camera halted. Some controls are no-ops on some models despite being represented in shared helper switches.

Isochronous negotiation mutates endpoint `wMaxPacketSize` in the active configuration cache. This is specialized behavior and must stay aligned with GSPCA's expectation for retries.

Button handling polls a register during dequeue callbacks and acknowledges presses by writing back to the device. Any USB error here shares the same `usb_err` channel as video control operations.

## Test/Build Signals

Build coverage should compile with and without `CONFIG_INPUT` and `CONFIG_PM`, ensuring both descriptor tables, button callback fields, and suspend/resume members type-check.

Runtime coverage should include at least one camera per model family if available. Signals include correct interface rejection/acceptance, mode table exposure, stream start and stop for each resolution, valid frame boundaries from `cit_find_sof()`, stable control changes with restart-required models, and clean disconnect with button state release.

IBM NetCamera Pro testing should explicitly cover `ibm_netcam_pro=1`, bandwidth negotiation fallback, vertical-flip input status, and optional `rca_input=1`. Model 2 tests should verify that lighting control is grabbed while streaming and released on stop.
