# Research: sources/linux/include/dt-bindings/dma/nbpfaxi.h

## Purpose
Defines request polarity/level flags for the Renesas NBPFAXI DMA binding. These values describe how a slave request line should be interpreted.

## Important APIs/Data Structures
Exports `NBPF_SLAVE_RQ_HIGH`, `NBPF_SLAVE_RQ_LOW`, and `NBPF_SLAVE_RQ_LEVEL` as bit flags.

## Control Flow
There is no executable flow. DTS channel specifiers combine these flags, and the NBPFAXI DMA driver configures request sensing accordingly.

## Dependencies
No includes. It depends on the NBPFAXI binding and driver assigning the same meaning to the flag bits.

## Integration Points
Used in Renesas NBPFAXI DMA device-tree descriptions for peripherals whose DMA request line polarity or level/edge behavior must be declared.

## Risks
Incorrect polarity or level configuration can make DMA requests appear stuck active or never asserted. The header does not define invalid flag combinations, so validation is left to the consumer driver.

## Test/Build Signals
Build signals are DTS preprocessing success. Runtime signals are working DMA handshakes and absence of request-timeout behavior for NBPFAXI channels.
