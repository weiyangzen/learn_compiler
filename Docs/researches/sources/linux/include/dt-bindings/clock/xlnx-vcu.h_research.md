# Research: sources/linux/include/dt-bindings/clock/xlnx-vcu.h

## Purpose
Defines clock IDs for the Xilinx VCU clock binding. The constants identify encoder and decoder core/MCU clocks and the total number of clocks.

## Important APIs/Data Structures
Exports `CLK_XVCU_ENC_CORE`, `CLK_XVCU_ENC_MCU`, `CLK_XVCU_DEC_CORE`, `CLK_XVCU_DEC_MCU`, and `CLK_XVCU_NUM_CLOCKS`.

## Control Flow
No code executes here. DTS nodes use these IDs in clock specifiers, and the Xilinx VCU provider or consumer code interprets the index.

## Dependencies
No includes. It depends on the VCU clock provider exposing exactly this small indexed clock set.

## Integration Points
Used by Xilinx VCU device-tree descriptions to wire encoder/decoder sub-blocks to their clocks in a readable way.

## Risks
`CLK_XVCU_NUM_CLOCKS` is a count, not a clock to request. Mixing encoder and decoder IDs can compile but break video encode/decode runtime behavior.

## Test/Build Signals
Build signals are DTS preprocessing success. Runtime signals are VCU driver probe success and correct clock enable/rate handling for encoder and decoder paths.
