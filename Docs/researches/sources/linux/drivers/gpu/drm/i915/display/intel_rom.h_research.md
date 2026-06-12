# Research: sources/linux/drivers/gpu/drm/i915/display/intel_rom.h

## Purpose

`intel_rom.h` declares the opaque option-ROM access API for i915 display code. It hides whether ROM bytes are read through PCI mapping or SPI registers.

## Important APIs/data structures

- Opaque `struct intel_rom`.
- Constructors: `intel_rom_spi(struct drm_device *drm)` and `intel_rom_pci(struct drm_device *drm)`.
- Read/search helpers: `intel_rom_read32()`, `intel_rom_read16()`, `intel_rom_read_block()`, `intel_rom_find()`, and `intel_rom_size()`.
- Cleanup: `intel_rom_free()`.

## Control flow

This header has no control flow. Callers create a backend-specific ROM object, use the generic readers/search helpers, and release it with `intel_rom_free()`.

## Dependencies

- Includes `<linux/types.h>` for fixed-width types, `loff_t`, and `size_t`.
- Forward-declares `struct drm_device` and `struct intel_rom`.

## Integration points

- Option ROM and VBT discovery code can include this header and stay backend-agnostic.
- The opaque type ensures callers use only the supported read/search/free operations.

## Risks

- The API does not advertise alignment or bounds requirements; callers need to use `intel_rom_size()` and know ROM parsing constraints.
- Constructor failure is represented by `NULL`, so all callers must handle missing ROM access.

## Test/build signals

- Header changes should compile in ROM/VBT parsing code.
- Runtime checks should exercise both constructors when hardware exposes both paths and verify cleanup on failure paths.
