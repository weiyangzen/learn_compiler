# Research: sources/linux/drivers/input/rmi4/rmi_f55.c

## Purpose
Implements Synaptics RMI4 Function 55 sensor-electrode discovery. It records raw and configured RX/TX electrode counts so other functions, especially diagnostics, can size reports correctly.

## Important APIs/Data Structures
`struct f55_data` stores the owning function, three query bytes, raw RX/TX electrode counts, and configured RX/TX counts. `rmi_f55_detect()` reads query/control registers and updates shared `rmi_driver_data` geometry fields. `rmi_f55_handler` binds function `0x55`.

## Control Flow
Probe allocates `f55_data`, stores it as driver data, and calls detect. Detect reads F55 queries, initializes configured counts from raw counts, writes them into shared driver data, and if sensor assignment is supported, reads receiver and transmitter assignment controls and counts entries not equal to `0xff` as enabled electrodes.

## Dependencies
Depends on RMI core reads, bit operations, and shared `rmi_driver_data`. It includes no input or IRQ path.

## Integration Points
F55 feeds `drv_data->num_rx_electrodes` and `num_tx_electrodes`, which F54 can use instead of raw diagnostic query counts. It is a discovery-only function handler with no config or attention callback.

## Risks
The source sets `cfg_num_tx_electrodes` and `drv_data->num_tx_electrodes` from `num_rx_electrodes` before optional assignment parsing, which looks suspicious and can affect F54 geometry when assignment reads fail. Control offsets for receiver/transmitter assignment are hard-coded as base + 1 and base + 2. Assignment buffers are fixed at 256 bytes.

## Test/Build Signals
Build signal is `rmi_f55_handler`. Runtime validation should check raw count reporting, configured count override when assignment controls are present, failure behavior when assignment reads fail, and F54 report dimensions after F55 discovery.
