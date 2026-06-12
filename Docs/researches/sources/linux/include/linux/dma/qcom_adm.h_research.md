# Research: sources/linux/include/linux/dma/qcom_adm.h

## Purpose
This header defines peripheral configuration for the Qualcomm ADM DMA controller.

## Important APIs/Data Structures
`struct qcom_adm_peripheral_config` stores a CRCI value and block size used to configure a peripheral DMA path.

## Control Flow
Peripheral drivers provide this configuration to the ADM DMA engine when setting up a slave transfer. The controller uses CRCI routing and block size to program the channel.

## Dependencies
It depends on Qualcomm ADM DMA implementation and DMA engine slave configuration paths.

## Integration Points
It is the small shared structure between Qualcomm peripheral drivers and the ADM DMA controller.

## Risks
Incorrect CRCI selection can route requests from the wrong peripheral. Block size mismatches can cause short transfers or FIFO errors.

## Test/Build Signals
Signals include ADM DMA client builds, transfer setup with valid CRCI values, block-size coverage, and peripheral DMA completion tests.
