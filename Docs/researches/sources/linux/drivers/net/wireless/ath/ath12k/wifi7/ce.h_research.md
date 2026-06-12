# Research: sources/linux/drivers/net/wireless/ath/ath12k/wifi7/ce.h

## Purpose
This header declares Wi-Fi 7 Copy Engine configuration tables used by chip hardware parameter code.

## Important APIs and Data Structures
- Target firmware CE config arrays are declared for QCN9274, WCN7850, and IPQ5332.
- Target service-to-CE maps are declared for the same chip families.
- Host CE config arrays are declared for QCN9274, WCN7850, and IPQ5332.
- The declared data types are `struct ce_pipe_config`, `struct service_to_pipe`, and `struct ce_attr`.

## Control Flow
There is no runtime control flow. The header only publishes external table symbols.

## Dependencies
The header depends on shared CE type definitions being visible to including files. It also depends on `ce.c` providing matching symbol definitions.

## Integration Points
Wi-Fi 7 hardware setup files include this header to assign CE config pointers in per-chip hardware parameter structures. HIF/HTC initialization later consumes those pointers.

## Risks
Header and implementation drift causes unresolved symbols or missing chip configuration. Since this header only declares arrays, size knowledge must come from separate constants or sentinel conventions used by consumers.

## Test and Build Signals
Successful link of Wi-Fi 7 hardware setup confirms declared symbols match definitions. Per-chip bring-up confirms the selected arrays are coherent with firmware.
