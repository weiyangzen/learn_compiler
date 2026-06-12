# Research: sources/linux/arch/arm64/boot/dts/rockchip/rk8xx.h

## Purpose
This header defines DTS constants for the Rockchip RK806 PMIC reset-mode property. It gives board authors readable names for the PMIC behavior selected during reboot or reset requests.

## Important APIs/data structures
The public data structure is a tiny enum-like macro set: `RK806_RESTART`, `RK806_RESET`, and `RK806_RESET_NOTIFY`. The file comment ties these values specifically to the `rockchip,reset-mode` property.

## Control flow
There is no executable logic. DTS consumers reference the macros in PMIC nodes, and the device tree compiler substitutes the numeric mode.

## Dependencies
It depends on the RK8xx/RK806 binding and driver interpreting these values consistently.

## Integration points
Integration is through Rockchip PMIC nodes in board DTS files and any reboot or reset sequencing that relies on the PMIC mode.

## Risks
Because the semantic differences are policy-oriented rather than obvious electrical settings, the main risk is choosing the wrong mode and getting unexpected reboot behavior. Renumbering would also be ABI-breaking for existing DTS users.

## Test/build signals
Build-time success only proves the constants resolve. Runtime signals come from actual restart/reset behavior on RK806-equipped systems.
