# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp.h

## Purpose
This header centralizes Qualcomm QMP PHY register definitions for multiple QSERDES and PCS generations. It acts as an umbrella include for versioned QMP register headers and defines common control/status bit masks used by QMP PHY drivers.

## Important APIs/Data Structures
- The file does not define callable APIs or structs. Its main interface is a set of included register headers and common macros.
- Included families cover QSERDES COM, TX/RX, lane-shared, PLL, and PCS generations from v2 through v8 plus USB43-specific headers.
- Common masks include `SW_RESET`, `SW_PWRDN`, `REFCLK_DRV_DSBL`, `SERDES_START`, `PCS_START`, `PHYSTATUS`, `PHYSTATUS_4_20`, `ARCVR_DTCT_EN`, `ALFPS_DTCT_EN`, `ARCVR_DTCT_EVENT_SEL`, `IRQ_CLEAR`, and `CLAMP_EN`.

## Control Flow
There is no runtime control flow. Compile-time consumers include this header to gain access to register offsets and common bit definitions. The include guard `QCOM_PHY_QMP_H_` prevents duplicate inclusion.

## Dependencies
- Depends on many sibling Qualcomm QMP register headers in the same source tree.
- Consumers rely on Linux bit macros such as `BIT()` being available through their include context.
- Used by QMP driver C files that program SERDES/PCS tables and status bits.

## Integration Points
- Provides the macro vocabulary used by USB, USB-C, PCIe, UFS, and Ethernet-style QMP PHY drivers.
- Keeps version-specific register names separate from driver logic, allowing SoC config tables to reference named offsets consistently.
- The common autonomous-mode, reset, power-down, and status bits are shared by drivers such as `phy-qcom-qmp-usbc.c`.

## Risks
- As an umbrella header, it can pull a large number of definitions into every consumer and hide accidental macro name collisions.
- Register-generation mismatches are easy: a driver can compile while using a v3 constant against a v5/v6 hardware layout if the configuration table is wrong.
- Any rename in a versioned register header can break multiple QMP drivers at compile time.

## Test/Build Signals
- Build signal: QMP drivers including this header should compile without missing register symbols.
- Static signal: generated or configured init tables should reference register macros from the matching hardware generation.
- Runtime signal comes from consumers: reset/start/status bit definitions should allow PHY init and status polling to complete.
