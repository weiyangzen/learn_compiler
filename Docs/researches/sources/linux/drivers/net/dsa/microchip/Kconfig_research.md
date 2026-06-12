# Research: sources/linux/drivers/net/dsa/microchip/Kconfig

## Purpose
This Kconfig file defines Microchip KSZ DSA driver configuration options, including the common switch core, I2C and SPI bus front ends, optional PTP support, and the KSZ8863/KSZ8873 SMI front end.

## Important APIs/Data Structures
- `NET_DSA_MICROCHIP_KSZ_COMMON` is the menuconfig for KSZ8, KSZ9, and LAN937x switch support and selects taggers and helper subsystems.
- `NET_DSA_MICROCHIP_KSZ9477_I2C` enables I2C-connected KSZ switches and selects `REGMAP_I2C`.
- `NET_DSA_MICROCHIP_KSZ_SPI` enables SPI-connected KSZ switches and selects `REGMAP_SPI`.
- `NET_DSA_MICROCHIP_KSZ_PTP` enables PTP clock/timestamp support for supported KSZ9563/LAN937x devices.
- `NET_DSA_MICROCHIP_KSZ8863_SMI` enables the SMI/MDIO-bitbang path for KSZ8863 and KSZ8873.

## Control Flow
There is no runtime control flow. The file controls build-time feature selection and dependency resolution.

## Dependencies
The common option depends on `NET_DSA` and selects KSZ taggers, IEEE 802.1Q helpers, DCB, and XPCS. Bus front ends depend on the common option and their bus subsystem. PTP has additional dependency constraints to keep the clock code linkable when common support is modular.

## Integration Points
The symbols are consumed by `drivers/net/dsa/microchip/Makefile` to build the common composite object, bus wrappers, and optional PTP object. They also make DSA tag protocol support available for KSZ packet handling.

## Risks
Because the common menu enables many chip families, object composition must stay aligned with Kconfig dependencies. PTP dependency logic is sensitive to built-in versus module combinations. The SMI option selects `MDIO_BITBANG`, so configurations without the expected MDIO support should be build-tested.

## Test/Build Signals
Build-test the common option as built-in and module, plus I2C, SPI, PTP, and SMI combinations. Expected signals are correct object inclusion, no missing tagger symbols, and no PTP link errors in mixed built-in/module configurations.
