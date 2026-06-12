# Research: sources/linux/drivers/staging/media/atomisp/pci/isp2400_input_system_private.h

## Purpose
Provides inline/private ISP2400 input-system register access helpers.

## Important APIs/Data Structures
Functions include `input_system_reg_store/load()`, `receiver_reg_store/load()`, `receiver_port_reg_store/load()`, and `input_system_sub_system_reg_store/load()`. They use base-address arrays plus register indexes and optional port/subsystem offsets.

## Control Flow
Each helper asserts valid IDs and base/offset availability, computes `base + offset + reg * sizeof(hrt_data)`, then calls `ia_css_device_store_uint32()` or `ia_css_device_load_uint32()`.

## Dependencies
Includes `input_system_public.h`, `device_access.h`, and `assert_support.h`; depends on `INPUT_SYSTEM_BASE`, `RX_BASE`, `MIPI_PORT_OFFSET`, and `SUB_SYSTEM_OFFSET`.

## Integration Points
Used by the public receiver/input-system programming API to access hardware registers.

## Risks
Assertions may be compiled differently across builds; invalid IDs can become unsafe hardware accesses if not guarded. Register index scaling assumes 32-bit `hrt_data` register alignment.

## Test/Build Signals
Compile catches storage-class and type issues. Hardware smoke tests should read/write harmless registers per input system, receiver port, and subsystem.
