# Research: sources/linux/drivers/net/can/c_can/c_can_platform.c

## Purpose
This file is the platform-bus wrapper for Bosch C_CAN/D_CAN controllers. It maps platform resources, selects register accessors and register maps, manages TI-style RAMINIT paths, hooks runtime/system PM, and registers devices through the shared C_CAN core.

## Important APIs/data structures
Local driver data instances describe Bosch C_CAN, Bosch D_CAN, TI DRA7 D_CAN, and TI AM3352/AM4372 D_CAN. `struct raminit_bits` arrays define syscon START/DONE bits for multi-instance TI SoCs. `struct c_can_raminit` in `c_can_priv` stores syscon RAMINIT state.

Important functions include register accessors for 16-bit/32-bit-aligned C_CAN and native 32-bit D_CAN, `c_can_hw_raminit_syscon()`, `c_can_hw_raminit()`, `c_can_plat_probe()`, `c_can_plat_remove()`, `c_can_suspend()`, and `c_can_resume()`.

## Control flow
Probe gets match data, clock, IRQ, and MMIO resource, allocates a common C_CAN netdev, then configures `c_can_priv` by IP type. C_CAN chooses accessors based on memory resource width. D_CAN selects D_CAN register maps/accessors and either syscon RAMINIT from the `syscon-raminit` device-tree property or direct function-register RAMINIT. The wrapper enables runtime PM and calls `register_c_can_dev()`.

Suspend/resume are supported for D_CAN. Suspend stops/detaches a running netdev and calls common `c_can_power_down()`, setting CAN sleeping state. Resume calls `c_can_power_up()`, marks the controller active, and reattaches/restarts the queue when running.

## Dependencies
The wrapper depends on platform devices, OF/property matching, clocks, MMIO resources, PM runtime, syscon/regmap, pinctrl behavior in the common core, and exported C_CAN helpers.

## Integration points
OF compatibles and platform IDs provide `struct c_can_driver_data`. Kconfig `CAN_C_CAN_PLATFORM` and `c_can/Makefile` build the wrapper. The common core calls back into the wrapper-provided `raminit` function during open/close and PM.

## Risks
RAMINIT is shared and protected by a global spinlock; wrong bit selection can affect the wrong CAN instance. Some TI platforms require a START pulse, while others require level behavior. `device_get_match_data()` must produce valid data; non-DT platform IDs rely on the platform bus matching path. Accessor choice from memory resource flags must match actual bus wiring.

## Test/build signals
Build signals include OF and non-OF platform configurations, `CONFIG_PM` on/off, and COMPILE_TEST coverage. Runtime checks should cover each compatible, syscon and direct RAMINIT, 16-bit and 32-bit resource flags, open/close, suspend/resume, and TX/RX through the shared core.
