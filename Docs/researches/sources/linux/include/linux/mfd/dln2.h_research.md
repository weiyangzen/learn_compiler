# Research: sources/linux/include/linux/mfd/dln2.h

## Purpose
This header defines the public child-driver interface for Diolan DLN-2 USB adapter MFD devices. It packages subdevice platform data, command encoding, event callback registration, and synchronous command transfer helpers.

## Important APIs/Data Structures
`DLN2_CMD(cmd, id)` combines a command and module ID. `struct dln2_platform_data` provides a sub-driver handle and port. `dln2_event_cb_t` is the interrupt-context callback signature. APIs include `dln2_register_event_cb`, `dln2_unregister_event_cb`, `dln2_transfer`, and inline TX-only/RX-only wrappers.

## Control Flow
Child drivers register callbacks for asynchronous events, then use `dln2_transfer` for request/response commands. Event callbacks execute in interrupt context and must copy data if it is needed after the call returns.

## Dependencies
The header relies on `struct platform_device` and fixed-width integer types supplied by normal kernel includes in users. Function implementations live in the DLN-2 MFD core.

## Integration Points
DLN-2 I2C, SPI, GPIO, or other subdrivers use this interface to talk through the USB parent. The `handle` and `port` fields bind a platform child to a hardware subfunction.

## Risks
Callbacks running in interrupt context cannot sleep. RX length is in/out state and must be initialized correctly. `dln2_transfer_tx` passes a NULL RX length, so core code must handle that path.

## Test/Build Signals
Build signals are DLN-2 child drivers resolving the prototypes. Runtime signals include successful command replies, correct payload lengths, event callback invocation, and no use-after-return of event payload buffers.
