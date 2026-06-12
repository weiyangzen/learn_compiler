# Research: sources/linux/include/soc/spacemit/k3-syscon.h

## Purpose
This header defines SpacemiT K3 clock/reset syscon register offsets across APBS, MPMU, APBC, APMU, DCIU, RCPU SYSCTRL, and RCPU UARTCTRL regions. It is the K3 counterpart to K1 syscon definitions and covers a broader peripheral set.

## Important APIs/Data Structures
The header includes `ccu.h` and provides PLL control offsets for PLL1 through PLL8, MPMU status/configuration/I2S clock controls, APBC peripheral clock/reset offsets, APMU controls for display, camera, USB, QSPI, DMA, AES, MCB, VPU, DTC, GPU, SDH, UCIE, RCPU, UFS, LCD/eDP, PCIe, EMAC, ESPI, and sensor clocks, DCIU DMA/TCM clock/reset offsets, and RCPU clock/reset offsets. PLL lock bits `POSR_PLL1_LOCK` through `POSR_PLL8_LOCK` are defined.

## Control Flow
There is no executable logic. Drivers use these offsets and lock bits to poll PLLs, configure gates, assert/deassert resets, and select clocks through regmap operations.

## Dependencies
It includes `"ccu.h"` for shared CCU auxiliary/regmap definitions and uses `BIT()` for lock-bit masks.

## Integration Points
It integrates with K3 clock and reset controller drivers and the auxiliary CCU model. It supports peripheral initialization for UART, timers, CAN, PWM, multimedia, storage, PCIe, Ethernet, display, and audio-related blocks.

## Risks
The file is a dense raw offset map; wrong region selection or offset reuse can corrupt unrelated registers. Similar peripheral names across APBC, APMU, DCIU, and RCPU regions require careful driver table construction.

## Test/Build Signals
Build signals are K3 clock/reset drivers compiling. Runtime signals include correct PLL lock polling, clock tree registration, reset controller behavior, and successful probe of K3 peripherals tied to these registers.
