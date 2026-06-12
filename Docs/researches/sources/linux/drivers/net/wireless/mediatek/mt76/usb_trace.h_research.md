# Research: sources/linux/drivers/net/wireless/mediatek/mt76/usb_trace.h

## Purpose
This header declares mt76 USB tracepoints for vendor register access and URB transfer activity.

## Important APIs/Data Structures
It defines event class `dev_reg_evt` for `usb_reg_rr` and `usb_reg_wr`, event class `urb_transfer` for `submit_urb` and `rx_urb`, and common fields for wiphy name, register/value pairs, URB pipe, and transfer length.

## Control Flow
The file is trace macro declarations only. It emits declarations for normal includes and definitions when included from `usb_trace.c` with `CREATE_TRACE_POINTS`.

## Dependencies
Dependencies include Linux tracepoint APIs, `struct urb`, and `struct mt76_dev` from `mt76.h`.

## Integration Points
The USB bus backend calls `trace_usb_reg_rr`, `trace_usb_reg_wr`, `trace_submit_urb`, and `trace_rx_urb` around control and bulk transfers.

## Risks
Trace formatting uses URB fields at completion/submission time; callers must pass valid URB pointers. Include path settings must match `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE usb_trace`.

## Test/Build Signals
Build validates trace macro expansion. Runtime signals include trace entries under the `mt76_usb` subsystem showing control-register and URB traffic.
