# Research: sources/linux/include/linux/mfd/qnap-mcu.h

## Purpose
`qnap-mcu.h` defines the shared interface for the QNAP MCU MFD driver. It describes board/MCU variant capabilities and exposes command execution helpers used by child drivers that communicate with the MCU over the core transport.

## Important APIs/Data Structures
`struct qnap_mcu` is opaque and represents the core MCU device. `struct qnap_mcu_variant` carries hardware description fields: UART baud rate, number of drive bays, fan PWM minimum/maximum bounds, and whether the platform has a USB LED.

The exported APIs are `qnap_mcu_exec()` and `qnap_mcu_exec_with_ack()`. `qnap_mcu_exec()` sends a command byte buffer and optionally receives a fixed-size reply buffer. `qnap_mcu_exec_with_ack()` sends a command and expects only acknowledgement semantics from the core implementation.

## Control Flow
Child drivers build command payloads, call the core execution helper with the opaque MCU pointer, and consume reply bytes if the command returns data. Variant data guides child behavior before issuing commands, for example fan PWM scaling, drive-bay enumeration, or USB LED feature registration. The header leaves serialization, framing, retries, ACK validation, and transport error handling to the core implementation.

## Dependencies
The header includes `<linux/types.h>` for integer and size types. It intentionally avoids exposing serial, firmware, workqueue, or locking details.

## Integration Points
The MCU core integrates with platform matching by attaching a `qnap_mcu_variant` to the device. Child drivers for fans, LEDs, drive status, or enclosure controls integrate by using `qnap_mcu_exec()` for request/reply commands and `qnap_mcu_exec_with_ack()` for write-only commands that require confirmation.

## Risks
Both command and reply buffers are raw byte arrays, so command layout is an external contract not type-checked by this header. Callers must pass exact sizes and must not expect a reply larger than `reply_data_size`. Variant fields are trusted by child code; incorrect board data could expose non-existent drives, write fan values outside valid ranges, or register unsupported LEDs.

## Test/Build Signals
Build signals include successful compilation of QNAP MCU core and child drivers using only the opaque type and variant structure. Runtime signals include command round trips with valid ACKs, reply-size validation, fan PWM limits respected for the variant, correct drive count reporting, and USB LED registration only when `usb_led` is true.
