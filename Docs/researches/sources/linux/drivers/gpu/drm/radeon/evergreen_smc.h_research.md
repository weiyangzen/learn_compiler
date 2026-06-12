# Research: sources/linux/drivers/gpu/drm/radeon/evergreen_smc.h

## Purpose

`evergreen_smc.h` defines packed data structures and firmware-header offsets used to communicate Evergreen memory-controller register tables to the GPU's SMC firmware. It specializes the broader RV770 SMC interface for Evergreen memory-controller register programming.

## Important APIs/Data Structures

- `SMC_EVERGREEN_MC_REGISTER_ARRAY_SIZE` sets the MC register array length to sixteen entries.
- `struct SMC_Evergreen_MCRegisterAddress` stores two 16-bit address fields, `s0` and `s1`.
- `struct SMC_Evergreen_MCRegisterSet` stores one set of sixteen 32-bit MC register values.
- `struct SMC_Evergreen_MCRegisters` combines a `last` marker, reserved padding, sixteen register addresses, and five register-value sets.
- Firmware header offsets include `EVERGREEN_SMC_FIRMWARE_HEADER_LOCATION`, `EVERGREEN_SMC_FIRMWARE_HEADER_softRegisters`, `EVERGREEN_SMC_FIRMWARE_HEADER_stateTable`, and `EVERGREEN_SMC_FIRMWARE_HEADER_mcRegisterTable`.

## Control Flow

There is no runtime control flow. The header enters one-byte packing with `#pragma pack(push, 1)`, declares the SMC binary-layout structures and constants, then restores the previous packing with `#pragma pack(pop)`.

## Dependencies

The header includes `rv770_smc.h`, inheriting common SMC definitions. It depends on fixed-width integer types such as `uint8_t`, `uint16_t`, and `uint32_t` being available through that include chain or prior includes. The packed layout depends on compiler support for `#pragma pack`.

## Integration Points

Consumers use these definitions when parsing or constructing SMC firmware tables, especially MC register tables located through the firmware header. The structure layout must match what the SMC firmware expects in memory, so it forms a binary contract between the kernel driver and firmware image.

## Risks

Binary layout drift is the primary risk. Removing packing, changing field order, changing array length, or using the wrong firmware-header offsets would cause the driver to read or write invalid firmware table data. The header also assumes five MC register data sets; code using a different firmware generation must not silently reuse the Evergreen layout if the firmware contract differs.

## Test/Build Signals

Build signals include successful inclusion alongside `rv770_smc.h` and availability of fixed-width integer types. Runtime signals include successful SMC firmware table discovery at `0x100`, valid MC register table offsets, and stable power-management or memory-clock transitions that rely on firmware MC register programming.
