# Research: sources/linux/drivers/media/usb/as102/as102_usb_drv.h

## Purpose
This header defines the AS102 USB command constants, supported device IDs/names, the USB command token layout, and the URB completion prototype.

## Important APIs/data structures
Constants `AS102_USB_DEVICE_TX_CTRL_CMD` and `AS102_USB_DEVICE_RX_CTRL_CMD` identify vendor control requests. VID/PID and name macros cover the Abilis reference design, PCTV 74e, Elgato EyeTV DTT Deluxe, nBox DVB-T dongle, and Sky Italia Digital Key. `struct as10x_usb_token_cmd_t` stores one AS10x command and one response.

## Control flow
The header is used during probe to match USB devices and during bus-adapter initialization to point `bus_adap.cmd` and `bus_adap.rsp` at the embedded token command and response. `as102_urb_stream_irq()` is declared for use by the USB URB setup path.

## Dependencies
The token structure depends on `struct as10x_cmd_t` from `as10x_cmd.h`; users of the URB completion prototype also require USB types.

## Integration points
`as102_usb_drv.c` uses every ID/name macro and exports endpoint/control behavior to the common AS10x command layer through the token structure.

## Risks
Changing VID/PID constants affects device binding. Changing the token layout breaks assumptions in `as102_usb_probe()` that command and response buffers are adjacent members of `bus_adap.token.usb`.

## Test/build signals
Compile-time validation should catch missing `as10x_cmd_t` visibility. Runtime validation is device binding for each VID/PID and successful AS10x command exchange through TX/RX vendor requests.
