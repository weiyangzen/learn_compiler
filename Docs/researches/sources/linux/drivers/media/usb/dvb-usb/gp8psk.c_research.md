# Research: sources/linux/drivers/media/usb/dvb-usb/gp8psk.c

## Purpose
`gp8psk.c` implements the DVB USB driver for Genpix 8PSK/SkyWalker DVB-S receivers. It handles Cypress FX2 firmware, board power sequencing, optional BCM4500 firmware loading, frontend attachment, and USB streaming.

## Important APIs/Data Structures
`struct gp8psk_state` provides an 80-byte shared USB control buffer. Main APIs are `gp8psk_usb_in_op()`, `gp8psk_usb_out_op()`, `gp8psk_load_bcm4500fw()`, `gp8psk_power_ctrl()`, `gp8psk_streaming_ctrl()`, and `gp8psk_frontend_attach()`. `gp8psk_fe_ops` bridges the external `gp8psk-fe` frontend to the USB control helpers.

## Control Flow
`gp8psk_usb_probe()` calls `dvb_usb_device_init()` with `gp8psk_properties`. On power-up, the driver reads configuration state, boots the 8PSK block, logs firmware/FPGA versions, optionally loads BCM4500 firmware for Rev.1, starts LNB/intersil power, and arms or aborts transfer. Frontend attach calls `gp8psk_fe_attach()` with revision information. Streaming toggles `ARM_TRANSFER`.

## Dependencies
The file depends on `gp8psk.h`, `gp8psk-fe.h`, DVB USB core, rc-core indirectly, USB firmware support, and the firmware files `dvb-usb-gp8psk-01.fw` and `dvb-usb-gp8psk-02.fw`.

## Integration Points
It registers `dvb_usb_gp8psk` with a Genpix USB ID table and exposes a single bulk stream on endpoint `0x82`. It uses generic bulk control endpoint `0x01` for firmware chunk writes and delegates demod behavior to `gp8psk_fe_attach()`.

## Risks
The power-off path contains a duplicated `BOOT_8PSK` conditional, which is a maintainability smell. Firmware chunk parsing relies on a sentinel byte and fixed 64-byte maximum. The CW3K product ID appears in power logic but not in the declared device descriptions.

## Test/Build Signals
Build requires `gp8psk-fe` declarations and USB IDs. Runtime signals are successful firmware requests, version logs, `ARM_TRANSFER` streaming, and frontend registration.
