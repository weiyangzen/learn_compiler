# Research: sources/linux/include/linux/mfd/samsung/irq.h

## Purpose
This header enumerates Samsung S2M/S5M PMIC interrupt sources and masks across supported chip families.

## Important APIs and Data Structures
The dominant symbol family is `S2MPG10_IRQ` across 455 lines. Representative macros/constants: `S2MPA01_IRQ_PWRONF_MASK`, `S2MPA01_IRQ_PWRONR_MASK`, `S2MPA01_IRQ_JIGONBF_MASK`, `S2MPA01_IRQ_JIGONBR_MASK`, `S2MPA01_IRQ_ACOKBF_MASK`, `S2MPA01_IRQ_ACOKBR_MASK`, `S2MPA01_IRQ_PWRON1S_MASK`, `S2MPA01_IRQ_MRB_MASK`, `S2MPA01_IRQ_RTC60S_MASK`, `S2MPA01_IRQ_RTCA1_MASK`, `S2MPA01_IRQ_RTCA0_MASK`, `S2MPA01_IRQ_SMPL_MASK`, `S2MPA01_IRQ_RTC1S_MASK`, `S2MPA01_IRQ_WTSR_MASK`, `S2MPA01_IRQ_INT120C_MASK`, `S2MPA01_IRQ_INT140C_MASK`, and 145 more. Enums and enum-style groups: `s2mpa01_irq`, `s2mpg10_common_irq`, `s2mpg10_irq`, `s2mpg11_common_irq`, `s2mpg11_irq`, `s2mps11_irq`, `s2mps14_irq`, `s2mpu02_irq`, `s2mpu05_irq`, `s5m8767_irq`. Representative enum values: `S2MPA01_IRQ_PWRONF`, `S2MPA01_IRQ_PWRONR`, `S2MPA01_IRQ_JIGONBF`, `S2MPA01_IRQ_JIGONBR`, `S2MPA01_IRQ_ACOKBF`, `S2MPA01_IRQ_ACOKBR`, `S2MPA01_IRQ_PWRON1S`, `S2MPA01_IRQ_MRB`, `S2MPA01_IRQ_RTC60S`, `S2MPA01_IRQ_RTCA1`, `S2MPA01_IRQ_RTCA0`, `S2MPA01_IRQ_SMPL`, and 194 more.

## Control Flow
There is no executable control flow in this header; it is a declarative hardware contract. Runtime flow is driven by MFD/core and child drivers that include it, select enum IDs, then read, update, or mask the listed registers through their bus/regmap layer.

## Dependencies
The header has no direct include dependencies and relies on consumers or forward declarations for surrounding kernel types.

## Integration Points
Integration points are regmap-IRQ tables, parent PMIC interrupt handlers, wakeup handling, and child drivers that map enum IRQ IDs to regulator, RTC, power-key, thermal, and fault events.

## Risks
The header exposes a large hardware contract; off-by-one enum use, wrong variant tables, or stale register offsets can silently target the wrong hardware field. Interrupt status and mask bits must be kept aligned; acknowledging or masking the wrong bit can lose wake, fault, alarm, or power-button events. Voltage selector masks and ramp-delay constants are safety-sensitive because incorrect values can over/under-voltage rails or break suspend sequencing.

## Test and Build Signals
Build and test signals include the header compiles for every enabled consumer; enum IDs remain in sync with driver tables; register masks are used with the expected regmap width and access permissions; IRQ-domain or regmap-IRQ tables deliver the expected named events; regulator descriptors produce correct voltage counts, enable masks, and suspend/ramp behavior.
