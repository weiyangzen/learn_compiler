# Research: sources/linux/drivers/media/usb/gspca/m5602/m5602_core.c

## Purpose
Implements the ALi m5602 USB bridge GSPCA subdriver. It owns USB registration for device `0402:5602`, bridge register access, sensor I2C access through bridge commands, sensor detection, stream start/stop dispatch, and packet framing for raw Bayer video.

## Important APIs/Data Structures
Public helper APIs are `m5602_read_bridge`, `m5602_write_bridge`, `m5602_read_sensor`, and `m5602_write_sensor`. Static USB command templates `sensor_urb_skeleton` and `bridge_urb_skeleton` are copied into `gspca_dev.usb_buf` for control transfers. Module parameters are `force_sensor`, `dump_bridge`, and `dump_sensor`. The GSPCA entry is `sd_desc`, with callbacks for `config`, `init`, `init_controls`, `start`, `stopN`, and `pkt_scan`.

## Control Flow
`m5602_probe` registers the subdriver through `gspca_dev_probe`. `m5602_configure` optionally dumps bridge registers, then calls `m5602_probe_sensor`, which tries PO1030, MT9M111, S5K4AA, OV9650, OV7660, and S5K83A in order unless `force_sensor` changes sensor behavior inside each probe. Initialization and control setup delegate to the selected `m5602_sensor`. Stream start calls the sensor `start` callback, then sends the bridge start command. Packet scanning detects frame delimiters of the form `ff xx xx xx ff ff`, closes the previous frame, starts a new one after the six-byte header, and otherwise appends packets after stripping a four-byte URB header.

## Dependencies
The file includes only the listed m5602 sensor headers. It uses Linux USB control messages, GSPCA frame APIs, V4L2 control setup through sensor callbacks, and bridge/sensor register constants exposed by the m5602 headers.

## Integration Points
Sensor drivers depend on the bridge and sensor accessors in this file for all register programming. GSPCA depends on `sd_desc` for the driver lifecycle. `m5602_disconnect` calls the selected sensor `disconnect` before `gspca_disconnect`.

## Risks
`m5602_start_transfer` does not check the return value of `sd->sensor->start`, so a sensor start failure can be hidden until the bridge command or stream data fails. `m5602_read_sensor` comments that one-byte register reads work with OV9650 but have issues with PO1030, making I2C read semantics a known fragile area. `m5602_disconnect` assumes `sd->sensor` is valid. Dumping all bridge registers is explicitly documented as likely to break the camera until power-cycled.

## Test/Build Signals
Compile signals include successful linkage of all sensor callback references and exported bridge/sensor accessors. Runtime signals include correct sensor probe selection, successful V4L2 mode exposure through `cam.cam_mode`, bridge USB control transfers returning nonnegative byte counts, and coherent frame boundaries in `m5602_urb_complete`.
