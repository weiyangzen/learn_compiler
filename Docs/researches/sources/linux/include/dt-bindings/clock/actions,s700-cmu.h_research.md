# Research: sources/linux/include/dt-bindings/clock/actions,s700-cmu.h

## Purpose
Defines device-tree clock ID constants for the Actions Semi S700 CMU clock controller.

## Important APIs/Data Structures
IDs cover PLLs, CPU/device/AHB/APB/NOC/HP clocks, GPIO/timer/media/storage/serial/USB/LCD/HDMI/audio/sensor/ethernet clocks, and `CLK_NR_CLKS`.

## Control Flow
DTS nodes reference IDs from this header, and the S700 CMU driver resolves them to common-clock handles.

## Dependencies
Self-contained device-tree binding constants; consumers are DTS files and the matching clock provider driver that interprets the numeric IDs.

## Integration Points
Integrates Actions Semi S700 CMU DT clock references with the common clock framework provider for that SoC or clock block.

## Risks
The binding values are stable ABI; table indexes in the provider must match sparse and sequential IDs, including USB and media clocks.

## Test/Build Signals
Build signals include DTS inclusion and provider table bounds; runtime signals include successful clock lookup for S700 peripherals.
