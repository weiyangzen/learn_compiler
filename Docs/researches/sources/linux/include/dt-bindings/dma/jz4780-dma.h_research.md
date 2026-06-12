# Research: sources/linux/include/dt-bindings/dma/jz4780-dma.h

## Purpose
Defines DMA request type numbers for the Ingenic JZ4780 DMA controller. The constants correspond to values written to the controller request-type register for each channel.

## Important APIs/Data Structures
Exports `JZ4780_DMA_*` request IDs for I2S, SADC, UART, SSI, MSC, PCM, SMB/I2C-style controllers, DES, and `JZ4780_DMA_AUTO`.

## Control Flow
No executable flow. DTS DMA specifiers use these request IDs; the JZ4780 DMA driver programs the selected request type when configuring a channel.

## Dependencies
No includes. It depends on the JZ4780 DMA hardware request map and Linux driver using the same numeric DRTn values.

## Integration Points
Used by JZ4780 peripheral nodes to connect their TX/RX DMA requests to the DMA controller provider.

## Risks
The IDs are sparse hardware values, not dense array positions. A wrong request ID can bind a channel to another peripheral request and compile cleanly but fail at runtime.

## Test/Build Signals
Build signals are DTS preprocessing success. Runtime signals are DMA request activity for the intended peripheral and absence of transfer stalls caused by wrong request routing.
