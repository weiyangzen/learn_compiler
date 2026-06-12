# Research: sources/linux/include/linux/mfd/intel-m10-bmc.h

## Purpose
This header defines the Intel MAX 10 Board Management Controller MFD interface and register constants. It covers N3000 and N6000 register maps, secure update doorbells, flash staging regions, telemetry ranges, CSR mapping, firmware state tracking, and flash bulk operations.

## Important APIs/Data Structures
Major structures are `struct m10bmc_csr_map`, `struct intel_m10bmc_platform_info`, `struct intel_m10bmc_flash_bulk_ops`, and `struct intel_m10bmc`. Constants define system/flash windows, MAC/version registers, RSU progress/status values, host status values, security reconfiguration addresses, N6000 flash mux/FIFO fields, and timeouts. APIs include `m10bmc_raw_read`, `m10bmc_sys_read`, `m10bmc_sys_update_bits`, firmware-state setter, and device init.

## Control Flow
The parent initializes platform-specific CSR mappings and child cells. Secure-update flows coordinate doorbell state, firmware availability, staging flash access, and flash locks. `m10bmc_raw_read` wraps regmap reads with device logging on failure.

## Dependencies
The header depends on bitfield, bit, device logging, regmap, rwsem, MFD cell, and register range types.

## Integration Points
It integrates BMC core, hwmon, nvmem/flash update, security update, and board-management children. Platform info abstracts differences between supported cards.

## Risks
Secure update timeout values are long and hardware-sensitive. Flash writes must be serialized with lock/unlock operations, and firmware state can temporarily block register handshakes.

## Test/Build Signals
Build signals include MAX10 BMC children compiling against shared structs. Runtime signals include successful CSR reads, telemetry discovery, MAC/version parsing, RSU progress transitions, and flash lock behavior.
