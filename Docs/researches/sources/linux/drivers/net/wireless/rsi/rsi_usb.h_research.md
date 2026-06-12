# Research: sources/linux/drivers/net/wireless/rsi/rsi_usb.h

## Purpose
`rsi_usb.h` defines the RSI USB transport constants, endpoint bookkeeping, receive URB control blocks, and small queue/event helper behavior for USB devices.

## Important APIs/Data Structures
Constants cover vendor/product IDs, firmware status and target-access registers, vendor register read/write requests, endpoint IDs, URB counts, and buffer sizes. `struct rx_usb_ctrl_block` tracks a receive buffer, URB, RX SKB, and endpoint number. `struct rsi_91x_usbdev` stores USB device/interface pointers, endpoint tables, TX buffer, RX queue, RX thread, and write-failure status.

## Control Flow
The USB implementation uses these definitions to identify devices, configure bulk endpoints, submit receive URBs, queue received SKBs, and write firmware/register control requests. Inline helpers report USB queues as always not full and event waits as indefinite because the USB transport does not require SDIO-style buffer status polling.

## Dependencies
It includes `linux/usb.h`, `rsi_main.h`, and `rsi_common.h`, and depends on RSI queue constants such as `QUEUE_NOT_FULL` and `EVENT_WAIT_FOREVER`.

## Integration Points
The header integrates USB probe/URB handling with the common RSI core, firmware boot register access, receive worker thread, and core TX path.

## Risks
Endpoint enumeration and buffer sizes are hardware ABI constraints. URB lifetime, RX queue ownership, and write-failure handling must be kept consistent with the USB implementation. The inline queue status behavior differs from SDIO and should not be generalized to other transports.

## Test/Build Signals
Signals include USB ID table builds, probe on 9113/9116 USB devices, firmware-ready status reads, RX URB recycling, TX bulk transfer success, disconnect cleanup, and sustained traffic without RX queue leaks.
