# Research: sources/linux/drivers/media/usb/gspca/nw80x.c

## Purpose
Implements the GSPCA DivIO NW80x driver for NW800, NW801, NW802, and related ET31x110 webcams. It supports many device variants through large register-script tables and limited runtime controls.

## Important APIs/Data Structures
`struct sd` embeds GSPCA state plus auto-exposure resolution, autogain counters, bridge type, and webcam type. `enum bridges` and `enum webcams` classify supported hardware; `webcam_chip` maps webcam type to expected bridge. `cif_mode` and `vga_mode` expose JPGL formats. Large `*_init` and `*_start` arrays encode register and I2C command streams parsed by `reg_w_buf`. Low-level helpers include `reg_w`, `reg_r`, `i2c_w`, `swap_bits`, `setgain`, `setexposure`, `setautogain`, and `nw802_test_reg`.

## Control Flow
Config autodetects the bridge by testing register existence, optionally refines ET31x110 webcam type from GPIO, validates the module-selected `webcam` type, and assigns mode tables. Init writes bridge-specific initialization arrays. Start writes the webcam's primary start script and, for P35u, KR651US, and Proscope, appends resolution-specific QVGA/VGA scripts and a final script. Stop clears the go bit for non-NW801 devices and turns off LEDs for supported webcams. Packet scan detects an eight-byte JPGL frame header and starts a new frame after it.

## Dependencies
Uses only `gspca.h` among listed includes. It depends on USB vendor control transfers, GSPCA frame APIs, V4L2 control clusters, and GSPCA autogain helpers `gspca_expo_autogain` and `gspca_coarse_grained_expo_autogain`.

## Integration Points
The USB table covers Logitech, DVC, EZCam, Mustek, DivIO, and other NW80x-compatible IDs. The `webcam` module parameter chooses or refines camera subtype. GSPCA `dq_callback` calls `do_autogain`, which periodically reads average luma registers and adjusts V4L2 exposure/gain controls.

## Risks
The driver is highly table-driven, so a wrong byte in a start array can break a device with little local structure to validate it. Autodetection writes test values to registers and reads them back, which can have side effects on unknown hardware. Only selected webcams expose gain/exposure/autogain controls; others stream with fixed script values. `reg_r` zeroes the whole USB buffer on error to avoid uninitialized reads, but higher-level logic may still continue with `usb_err` set.

## Test/Build Signals
Build validates large static tables, USB ID table, V4L2 controls, and GSPCA autogain callbacks. Runtime signals include correct bridge/webcam detection, mode count selection, successful script playback, LED/go-bit stop behavior, JPGL frame header splitting, and stable autogain on P35u/KR651US/control-capable devices.
