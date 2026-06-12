# Research: sources/linux/include/soc/microchip/mpfs.h

## Purpose
Declares Microchip PolarFire SoC system-controller messaging structures and helper APIs, plus optional reset-controller registration through the MPFS clock/reset integration.

## Important APIs/Data Structures
`struct mpfs_mss_msg` describes a mailbox transaction with opcode, command size/data, response pointer, and mailbox/response offsets. `struct mpfs_mss_response` stores response status, message pointer, and response size. When `CONFIG_POLARFIRE_SOC_SYS_CTRL` is enabled, APIs include `mpfs_blocking_transaction()`, `mpfs_sys_controller_get()`, and `mpfs_sys_controller_get_flash()`. When MPFS clock support is enabled with reset support, `mpfs_reset_controller_register()` is declared; otherwise a stub may return 0.

## Control Flow
Clients obtain a system-controller handle, populate a message and response storage, perform a blocking transaction with the MSS/system controller, and inspect response status/data. Clock driver code can register a reset controller backed by a regmap when the relevant configs are enabled.

## Dependencies
Includes Linux types, OF device, and regmap headers. Function availability is controlled by `CONFIG_POLARFIRE_SOC_SYS_CTRL`, `CONFIG_MCHP_CLK_MPFS`, and `CONFIG_RESET_POLARFIRE_SOC`.

## Integration Points
Used by MPFS platform drivers needing system-controller services, flash access via the controller, or reset-controller registration tied to clock infrastructure.

## Risks
API declarations are config-gated, so users need matching Kconfig dependencies. Message offsets and sizes must match firmware mailbox layout. The disabled reset stub has a different second-parameter type in the header, so callers must compile only in compatible config paths.

## Test/Build Signals
Build signals include MPFS users compiling under enabled and disabled config combinations. Runtime signals include successful blocking transactions, valid response status/size, flash handle retrieval where supported, and reset controller registration through the clock driver.
