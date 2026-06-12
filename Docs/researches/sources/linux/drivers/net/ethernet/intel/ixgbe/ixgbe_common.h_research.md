# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_common.h

## Purpose

`ixgbe_common.h` is the public declaration surface for the generic ixgbe hardware helper layer. It exposes common MAC, EEPROM, address-filter, flow-control, firmware, PCI config, thermal, Rx/Tx, and link helper APIs implemented primarily by `ixgbe_common.c`, and it defines inline register access wrappers and logging macros used throughout the driver.

## Important APIs and Data Structures

The header is centered on `struct ixgbe_hw`, declared through included driver headers. It declares initialization and lifecycle helpers such as `ixgbe_init_hw_generic`, `ixgbe_start_hw_generic`, `ixgbe_start_hw_gen2`, `ixgbe_stop_adapter_generic`, and `ixgbe_clear_hw_cntrs_generic`. NVM APIs include generic EEPROM initialization, bit-bang and EERD/EEWR readers and writers, checksum calculate/validate/update helpers, and version extraction helpers for ETrack, OEM product version, and option ROM.

Address and filtering APIs cover RAR manipulation, multicast list programming, VMDq association, unicast table initialization, VLAN filter table programming, SAN MAC retrieval, WWN prefix extraction, MAC/VLAN anti-spoofing, and Rx packet-buffer sizing. Link and flow-control APIs include autonegotiation helpers, generic flow-control setup/enablement, MAC link checking, multispeed fiber setup, and soft rate-select control. Firmware and management helpers include host-interface command submission, firmware PHY activity, driver-version reporting, and management-presence checks.

The header also defines failure sentinels such as `IXGBE_FAILED_READ_REG`, thermal sensor I2C offsets, `ixgbe_mvals_8259X`, and register-access helpers `IXGBE_WRITE_REG`, `IXGBE_WRITE_REG64`, `IXGBE_READ_REG`, array access macros, and `IXGBE_WRITE_FLUSH`.

## Control Flow

This file contains little runtime control flow, but its inline accessors are important. `ixgbe_removed` treats a null `hw_addr` as a removed device. `ixgbe_write_reg` and `ixgbe_write_reg64` read `hw->hw_addr` with `READ_ONCE`, skip writes if the device appears removed, and then write to the MMIO offset. `writeq` is supplied for platforms that lack it by splitting a 64-bit write into two 32-bit writes. `IXGBE_WRITE_FLUSH` performs a status-register read to force posted MMIO writes out.

## Dependencies

The header includes `ixgbe_type.h` and `ixgbe.h`, so it depends on the core hardware type definitions, adapter structure, register constants, netdev mapping, and kernel I/O primitives available through those includes. The logging macros depend on `struct ixgbe_adapter`, `net_device`, `pdev`, and the Linux `netdev_*`, `dev_*`, and `netif_*` logging APIs.

## Integration Points

Device-specific ixgbe source files include this header to install generic functions in their operation tables and to call common helpers directly. The register macros are a driver-wide abstraction point for MMIO access and device-removal tolerance. `ixgbe_hw_to_netdev` and the logging macros connect the hardware-centric shared code back to Linux netdev and device logging. The function declarations also form the contract used by DCB, PHY, SR-IOV, ethtool, probe, reset, and management paths.

## Risks

Because this header defines the low-level register write macros, any semantic change affects most of the driver. The null-address removal check protects writes but does not make all callers safe if they assume a write happened. `writeq` fallback ordering is architecture-sensitive. The logging macros assume `hw->back` is a valid `struct ixgbe_adapter`; using them before adapter back-pointers are set would be unsafe. Broad includes also mean this header can amplify compile-time coupling.

## Test and Build Signals

The primary build signal is successful compilation of every ixgbe object that includes `ixgbe_common.h`, especially with configurations that exercise 64-bit register writes, debug logging, DCB, SR-IOV, and thermal support. Runtime signals include safe behavior when a PCI device is removed or reset while common helpers are active, and correct netdev/device names in emitted diagnostic messages.
