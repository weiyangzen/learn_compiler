# Research: sources/linux/drivers/net/can/rockchip/Kconfig

## Purpose
Defines the build-time configuration switch for the Rockchip CAN FD controller driver.

## Important APIs/Data Structures
- `config CAN_ROCKCHIP_CANFD` is a tristate option labeled `Rockchip CAN-FD controller`.
- It depends on devicetree support through `OF`.
- It is available on `ARCH_ROCKCHIP` or with `COMPILE_TEST`.
- It selects `CAN_RX_OFFLOAD`, which the driver uses for receive and echo timestamp delivery.

## Control Flow
There is no runtime flow. Kconfig exposes this option only when dependencies are met; when selected, the sibling Makefile builds the `rockchip_canfd.o` composite object.

## Dependencies
Direct dependencies are OF and either Rockchip architecture or compile-test coverage. The selected CAN RX offload helper is required by the driver implementation.

## Integration Points
Feeds `CONFIG_CAN_ROCKCHIP_CANFD` into the Rockchip CAN kbuild file and ultimately controls inclusion of the platform driver matching Rockchip CAN FD devicetree compatibles.

## Risks
The Kconfig does not explicitly mention clocks, resets, runtime PM, or netdevice dependencies because those are normally supplied by broader kernel subsystems. Build-only coverage under `COMPILE_TEST` can catch C API drift but cannot validate Rockchip-specific clock/reset behavior.

## Test/Build Signals
`CONFIG_CAN_ROCKCHIP_CANFD=m` should produce `rockchip_canfd.ko`; `=y` should link it built-in. Menuconfig should hide the option without OF and expose it on Rockchip or compile-test configurations.
