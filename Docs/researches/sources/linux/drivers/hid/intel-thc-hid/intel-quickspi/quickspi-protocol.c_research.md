# Research: sources/linux/drivers/hid/intel-thc-hid/intel-quickspi/quickspi-protocol.c

## Purpose
Implements HIDSPI protocol operations over THC PIO/DMA, including touch-device reset, device/report descriptor retrieval, power command, input packet dispatch, GET/SET report commands, and HID report forwarding.

## Important APIs/data structures
Exports `quickspi_handle_input_data()`, `quickspi_get_report_descriptor()`, `quickspi_set_power()`, `reset_tic()`, `quickspi_get_report()`, and `quickspi_set_report()`. Internal helpers include `write_cmd_to_txdma()`, `quickspi_get_device_descriptor()`, and `acpi_tic_reset()`. Uses HIDSPI report headers/bodies, `struct quickspi_device`, THC DMA/PIO helpers, ACPI `_RST`, wait queues, and report completion flags.

## Control flow
`reset_tic()` enters resetting state, configures interrupt trigger, calls ACPI `_RST`, waits for reset ack from IRQ, validates reset response via interrupt-cause length and PIO read, then reads the device descriptor. Report descriptor retrieval sends a DMA command and waits until `quickspi_handle_input_data()` stores the descriptor and wakes the waiter. Input dispatch validates packet length and switches on input report type: descriptor response, command response, reset response, GET/SET responses, or live data. GET/SET report commands write through TXDMA and wait for completion flags set by incoming responses.

## Dependencies
Depends on Linux ACPI, bitfields, delay/HID headers, base THC device/DMA APIs, and local QuickSPI device/HID/protocol headers.

## Integration points
Called by PCI probe, PM recovery, HID raw_request callbacks, and IRQ RXDMA/non-DMA paths. Input data forwarding enters HID core through `quickspi_hid_send_report()`.

## Risks
`quickspi_set_report()` uses `buf + 1` and `buf_len - 1`; zero-length or malformed caller buffers would underflow. Completion flags are not reset before every command in all paths, so stale true values could complete waits early. `quickspi_get_report()` copies `qsdev->report_len` bytes without a caller-provided buffer length. Reset trigger selection calls use `true` both before and after reset despite the comment saying switch to edge trigger.

## Test/build signals
Build validates HIDSPI structures and THC APIs. Runtime signals include reset completion, correct device/report descriptor sizes, GET/SET report completions, data reports forwarded to HID, and no unsupported input report logs.
