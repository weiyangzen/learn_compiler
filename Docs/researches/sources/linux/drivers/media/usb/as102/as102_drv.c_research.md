# Research: sources/linux/drivers/media/usb/as102/as102_drv.c

## Purpose
This file is the DVB-facing AS102 driver layer. It registers the DVB adapter, frontend, demux, and dmxdev, wires demux feed callbacks to USB streaming, and bridges frontend operations to AS10x firmware commands.

## Important APIs/data structures
Important state lives in `struct as102_dev_t` and its `struct as10x_bus_adapter_t`. Module parameters include `dual_tuner`, `fw_upload`, `pid_filtering`, `ts_auto_disable`, `elna_enable`, and DVB `adapter_nr`. The frontend callback table is `as102_fe_ops`, which exposes tune, status, statistics, TPS, and stream-control operations.

## Control flow
`as102_dvb_register()` registers the adapter, initializes software demux structures, attaches the AS102 frontend, registers it, initializes mutexes, and optionally uploads firmware. Feed start calls optional hardware PID filtering, then starts USB URBs and optionally sends a firmware streaming command. Feed stop reverses this when the final feed is removed. Frontend callbacks serialize command traffic with `bus_adap.lock`.

## Dependencies
The file depends on DVB core/demux/frontend APIs, USB device state carried by `as102_usb_drv.c`, firmware upload from `as102_fw.c`, and command helpers in `as10x_cmd*.c`.

## Integration points
It is registered through `module_usb_driver(as102_usb_driver)`, while the actual USB driver object is defined in `as102_usb_drv.c`. It integrates with the frontend implementation through `dvb_attach(as102_attach, ...)`.

## Risks
Feed reference counting must stay balanced, especially when PID filtering or TS auto-disable commands fail. Command locking is essential because `adap->cmd` and `adap->rsp` are shared buffers. Firmware upload failure is tolerated, so later operations may encounter uninitialized-device behavior.

## Test/build signals
Build success requires the AS102 frontend headers and all AS10x command objects. Runtime signals include `Registered device`, successful frontend registration, firmware load logs when enabled, and TS packets delivered through demux feed callbacks.
