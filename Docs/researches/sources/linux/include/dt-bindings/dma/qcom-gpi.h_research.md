# Research: sources/linux/include/dt-bindings/dma/qcom-gpi.h

## Purpose
Defines protocol IDs for Qualcomm GPI DMA device-tree bindings. The constants identify the peripheral protocol handled by a GPI channel.

## Important APIs/Data Structures
Exports `QCOM_GPI_SPI`, `QCOM_GPI_UART`, and `QCOM_GPI_I2C`.

## Control Flow
No code executes. DTS channel specifiers include a protocol value, and the Qualcomm GPI DMA driver uses it when configuring TREs and channel behavior for the peripheral type.

## Dependencies
No includes. It depends on the Qualcomm GPI binding and driver accepting the same protocol enum.

## Integration Points
Used by Qualcomm SPI, UART, and I2C controller nodes that request DMA through a GPI provider.

## Risks
A wrong protocol ID can produce valid DT syntax but invalid DMA descriptor semantics for the peripheral. The small enum offers no compile-time validation of controller/protocol compatibility.

## Test/Build Signals
Build signals are DTS preprocessing success. Runtime signals are successful GPI DMA channel setup and working SPI/UART/I2C transfers.
