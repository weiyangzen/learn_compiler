# Research: sources/linux/drivers/net/dsa/mxl862xx/Kconfig

## Purpose

This Kconfig fragment defines the build-time option for the MaxLinear MxL862xx DSA switch driver.

## Important APIs and Data Structures

- `config NET_DSA_MXL862` is a tristate option named "MaxLinear MxL862xx".
- It depends on `NET_DSA`.
- It selects `CRC16`, needed by the host transport CRC-16 payload protection.
- It selects `NET_DSA_TAG_MXL_862XX`, the DSA tag protocol used by this switch family.

## Control Flow

Kconfig has no runtime control flow. At configuration time, enabling this option includes the driver as built-in or module and pulls in required dependencies.

## Dependencies

The option depends on DSA core support and selects CRC16 and the MxL862xx tag driver. The help text identifies supported switch family members and notes that one 10GE SerDes interface is typically used as the CPU port.

## Integration Points

The option controls the Makefile object `mxl862xx_dsa.o`. It integrates the MxL862xx driver into the kernel networking DSA driver menu.

## Risks

If the selected tag protocol is unavailable or incompatible, the switch cannot exchange correctly tagged frames with the CPU. Disabling CRC16 would break host API payload checks, which is why it is selected here. The help text is informational and does not enforce chip-specific resource differences.

## Test and Build Signals

Configuration tests should verify that `NET_DSA_MXL862=m` or `y` selects `CRC16` and `NET_DSA_TAG_MXL_862XX`. Build signals are successful compilation of the MxL862xx DSA objects under the selected configuration.
