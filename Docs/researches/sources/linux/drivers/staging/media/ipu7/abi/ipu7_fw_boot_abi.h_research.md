# Research: sources/linux/drivers/staging/media/ipu7/abi/ipu7_fw_boot_abi.h

## Purpose
This header defines the packed firmware boot ABI shared between the IPU7 host driver and firmware. It covers boot parameter register IDs, logger configuration, boot configuration payloads, secondary boot config shape, and firmware boot-state/error values.

## Important APIs/Data Structures
- `struct ia_gofo_logger_config` configures firmware logging severity and output channels.
- `enum ia_gofo_buttress_reg_id` names boot parameter slots used through buttress registers.
- `struct ia_gofo_boot_config` carries config version, supported client message versions, package/config addresses, uC frequency, reserved fields, and syscom queue configuration.
- `struct ia_gofo_secondary_boot_config` is a secondary boot variant with similar syscom context.
- `enum ia_gofo_boot_state` lists normal, shutdown, inactive, and critical `0xdead...` boot states.

## Control Flow
The host initializes `ia_gofo_boot_config`, writes its DMA address into the boot-config register, starts the uC, and polls `IA_GOFO_FW_BOOT_STATE_ID` until READY or a critical state. Shutdown writes `IA_GOFO_FW_BOOT_STATE_SHUTDOWN_CMD` and waits for INACTIVE.

## Dependencies
- Includes `ipu7_fw_common_abi.h` for packed address, version, TLV, and error primitives.
- Includes `ipu7_fw_syscom_abi.h` for `struct syscom_config_s` embedded in boot config.

## Integration Points
`ipu7-boot.c` uses these constants directly for register writes, boot state checks, and boot config allocation. `ipu7_fw_insys_config_abi.h` and `ipu7_fw_psys_config_abi.h` include this file for logger and boot support.

## Risks
This file is firmware ABI-critical: packing, field order, reserved sizing, and enum values must remain exact. Incorrect boot-state handling can cause false success, missed critical errors, or shutdown timeouts.

## Test/Build Signals
Compile-time structure availability is the first signal. Runtime signals are firmware boot reaching READY, shutdown reaching INACTIVE, and meaningful diagnostics for `0xdead` critical boot states.
