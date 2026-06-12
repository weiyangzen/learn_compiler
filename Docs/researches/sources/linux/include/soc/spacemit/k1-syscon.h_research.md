# Research: sources/linux/include/soc/spacemit/k1-syscon.h

## Purpose
This header defines SpacemiT K1 clock/reset syscon register offsets across APBS, MPMU, APBC, APMU, RCPU, RCPU2, and APBC2 register regions. It is a register map contract for K1 clock and reset drivers.

## Important APIs/Data Structures
The header includes `ccu.h` and exports offset macros for PLL software control registers, MPMU status/configuration registers, APBC peripheral clock/reset registers, APMU multimedia/storage/CPU/interconnect/PCIe/EMAC controls, RCPU clock/reset controls, RCPU2 PWM controls, and APBC2 peripheral controls. It also defines PLL lock bits `POSR_PLL1_LOCK`, `POSR_PLL2_LOCK`, and `POSR_PLL3_LOCK`.

## Control Flow
There is no executable control flow. Clock/reset drivers use the offsets to read lock status, set parent/rate/gate/reset bits, and program per-peripheral clock/reset registers.

## Dependencies
It includes `"ccu.h"`, which provides the SpacemiT CCU auxiliary wrapper and regmap context. It uses `BIT()` for PLL lock bits, assumed available through kernel include chains.

## Integration Points
It integrates with K1 clock, reset, and syscon code that needs named offsets for peripheral clocks such as UART, TWSI, PWM, timers, SDH, USB, QSPI, DMA, AES, VPU, GPU, audio, HDMI, PCIe, and EMAC.

## Risks
Offsets are SoC-specific and many names are similar across register regions. Using a K1 offset on K3 or the wrong syscon region can write unrelated hardware. Lock bit positions must match silicon documentation.

## Test/Build Signals
Build signals are K1 clock/reset drivers compiling with this header. Runtime signals include PLL lock detection, peripheral clock enable/reset behavior, and successful probe of devices whose registers are controlled by these offsets.
