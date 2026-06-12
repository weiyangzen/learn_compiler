# Research: sources/linux/include/linux/platform_data/arm-ux500-pm.h

## Purpose
Declares UX500 PRCMU/GIC power-management coordination functions.

## Important APIs/Data Structures
Prototypes cover GIC decouple/recouple, pending IRQ checks, CPU WFI state checks, GIC setting copy, and `ux500_pm_init(u32 phy_base, u32 size)`.

## Control Flow
Power-management code initializes with a physical base and size, copies GIC settings, decouples/recouples interrupt control around low-power states, and checks pending IRQ or CPU idle status.

## Dependencies
Uses `u32` and `bool` without including their defining headers, relying on the includer.

## Integration Points
Used by ST-Ericsson UX500 platform PM code, PRCMU logic, GIC handling, and CPU idle/suspend paths.

## Risks
Incorrect decouple/recouple sequencing can break interrupt delivery during suspend/resume. The header exposes platform-specific calls without stubs, so builds require matching implementations.

## Test/Build Signals
Build UX500 PM configurations. Runtime signals include successful idle entry/exit, no lost wake IRQs, and correct pending-IRQ detection.
