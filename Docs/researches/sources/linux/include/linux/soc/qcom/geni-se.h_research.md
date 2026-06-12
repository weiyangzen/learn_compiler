# Research: sources/linux/include/linux/soc/qcom/geni-se.h

## Purpose
Defines the Qualcomm GENI Serial Engine common API, register map, bit fields, FIFO/DMA helpers, clock/interconnect helpers, and protocol/mode enums used by serial protocol drivers.

## Important APIs/Data Structures
`enum geni_se_xfer_mode` selects FIFO, SE DMA, or GPI DMA. `enum geni_se_protocol_type` identifies SPI, UART, I2C, I3C, and related protocols. `struct geni_se` stores MMIO base, device, wrapper, core clock, performance table, and interconnect paths. The header defines command, IRQ, FIFO, DMA, hardware parameter, and version fields. Inline helpers read protocol, setup/cancel/abort commands, and derive FIFO depth/width. Public APIs initialize/select mode/configure packing, power resources on/off, manage clocks, prepare/unprepare DMA, manage interconnect bandwidth/tags, and load firmware.

## Control Flow
Protocol drivers initialize a `geni_se`, power resources on, select transfer mode, configure packing/clocking/FIFO watermarks, issue commands, service IRQs or DMA completions, and power resources off during idle/suspend.

## Dependencies
Depends on MMIO accessors, clocks, interconnect framework, DMA mapping, device types, and `CONFIG_QCOM_GENI_SE`.

## Integration Points
QUP/GENI SPI, UART, I2C, and I3C drivers use this as their shared hardware layer. Interconnect paths connect serial activity to NoC/core/DDR bandwidth votes.

## Risks
Command register programming is protocol-specific and order-sensitive. FIFO depth masks change with hardware version. DMA preparation/unpreparation must balance mappings.

## Test/Build Signals
Build signals include GENI protocol drivers with `CONFIG_QCOM_GENI_SE`. Runtime signals include correct protocol readback, command completion/cancel/abort IRQs, FIFO depth matching hardware, DMA transfers, and balanced interconnect votes.
