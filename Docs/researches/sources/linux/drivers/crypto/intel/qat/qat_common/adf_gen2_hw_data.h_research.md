# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_gen2_hw_data.h

## Purpose
This header defines generation-2 hardware constants and declares the higher-level hardware helper APIs implemented in `adf_gen2_hw_data.c`.

## Important APIs/Data Structures
- Register/mask definitions for AE-to-function maps, admin mailbox offsets, arbiter settings, power-gating bits, SSM watchdog registers, ECC registers, heartbeat counter count, and interrupt masks.
- Default ring-to-service map macro `ADF_GEN2_DEFAULT_RING_TO_SRV_MAP`.
- Function declarations for topology counting, ECC enablement, IOV thread configuration, interrupt control, capability derivation, watchdog setup, and DC op initialization.

## Control Flow
The header is mostly declarative. The only logic-like pieces are the CSR read/write macros for the AE-to-function mapping registers and simple register-offset construction macros for watchdog and ECC locations.

## Dependencies
It depends on `adf_accel_devices.h` and `adf_cfg_common.h` for device types, service-map shift constants, and CSR access macros.

## Integration Points
This file is the common reference point for gen2 hardware layout outside the ETR CSR block. The declared helpers are meant to be wired into a generation-specific `adf_hw_device_data` setup elsewhere in the driver.

## Risks
The file hard-codes many offsets and feature bits; if reused for the wrong stepping or SKU, multiple subsystems could misprogram hardware. The default service-map macro also embeds an assumption about how ring pairs are assigned between crypto and compression.

## Test/Build Signals
Build-time confidence comes from these constants compiling cleanly into multiple gen2 users. Runtime validation appears through correct mailbox access, thread-to-function programming, heartbeat sizing, and interrupt/watchdog behavior.
