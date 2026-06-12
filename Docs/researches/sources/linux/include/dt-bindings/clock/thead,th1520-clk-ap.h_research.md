# Research: sources/linux/include/dt-bindings/clock/thead,th1520-clk-ap.h

## Purpose
Defines application-processor clock IDs for the T-Head TH1520 platform. It includes CPU/peripheral clock roots and a separate VO/display clock block used by DTS consumers.

## Important APIs/Data Structures
The exported API is the `CLK_*` macro set. The first range names AP clocks such as CPU PLLs, GMAC/video/DPU/TEE PLLs, C910, bus, UART/I2C/SPI/GPIO/DMA/watchdog/timer, NPU, video, and memory-related clocks. The `VO clocks` range restarts at zero for display/video-output clocks such as GPU, DPU, HDMI, and MIPI-DSI clocks.

## Control Flow
No runtime logic exists in the header. DTS clock specifiers use these constants; the TH1520 AP or VO clock provider decodes the index within the appropriate provider node.

## Dependencies
No source includes. It depends on the provider instance selected in DTS because the AP and VO clock spaces both use small numeric ordinals.

## Integration Points
Used by TH1520 device trees for CPU/peripheral and display subsystem clock references. It bridges node-local clock indices to the platform clock driver.

## Risks
The VO section reuses values starting at zero, so using a VO ID against the AP provider or vice versa is a subtle DT bug. Generic `CLK_*` names can conflict with other headers in C compilation contexts. Provider-specific `#clock-cells` interpretation must be followed.

## Test/Build Signals
Build signals are successful DTS compilation. Runtime signals are clock provider lookup success for AP and VO nodes and display/peripheral probe failures when the wrong clock namespace is used.
