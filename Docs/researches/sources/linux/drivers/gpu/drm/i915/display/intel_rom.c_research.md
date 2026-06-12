# Research: sources/linux/drivers/gpu/drm/i915/display/intel_rom.c

## Purpose

`intel_rom.c` abstracts access to Intel option ROM data through either PCI ROM mapping or SPI register reads. It presents a small read/find/free API so callers can inspect ROM content without caring about the backing transport.

## Important APIs/data structures

- Private `struct intel_rom` stores backend state: PCI device and mapped ROM pointer for PCI access, uncore pointer and base offset for SPI access, total size, function pointers for reads, optional block reads, and optional cleanup.
- Constructors: `intel_rom_spi()` and `intel_rom_pci()`.
- Accessors: `intel_rom_read32()`, `intel_rom_read16()`, `intel_rom_read_block()`, `intel_rom_find()`, `intel_rom_size()`, and `intel_rom_free()`.
- SPI reads program `PRIMARY_SPI_ADDRESS`, `PRIMARY_SPI_REGIONID`, and use `PRIMARY_SPI_TRIGGER`, `SPI_STATIC_REGIONS`, and `OROM_OFFSET` registers.
- PCI reads use `pci_map_rom()`, `ioread32()`, `ioread16()`, and `memcpy_fromio()`.

## Control flow

`intel_rom_spi()` allocates a ROM object, stores the uncore pointer, selects the option ROM SPI region from `SPI_STATIC_REGIONS`, reads the option-ROM offset, fixes the size to `0x200000`, and installs SPI 32/16-bit read callbacks. `intel_rom_pci()` allocates a ROM object, maps the PCI ROM, records the returned size, and installs PCI read/block/free callbacks.

Read helpers dispatch through the function pointers. `intel_rom_read_block()` uses a native block callback when available; otherwise it reads 32-bit words in a loop. `intel_rom_find()` scans the ROM in 4-byte increments for a 32-bit needle. `intel_rom_free()` invokes backend cleanup if present and frees the object.

## Dependencies

- Linux PCI APIs and I/O memory accessors.
- DRM device for locating the PCI device or Intel uncore.
- `intel_uncore.h` and `intel_oprom_regs.h` for SPI-backed ROM access.
- `intel_rom.h` for public declarations.

## Integration points

- VBT/option-ROM discovery code can create a ROM object from SPI or PCI and use the common read API.
- PCI-backed callers get efficient block reads through `memcpy_fromio()`.
- SPI-backed callers depend on uncore MMIO register access and use the generic 32-bit fallback for block reads.

## Risks

- The generic block fallback increments by 4 bytes and writes `u32` values, so callers should request sizes aligned to the expected ROM parsing granularity.
- SPI size is fixed at 2 MiB; incorrect hardware assumptions could make scans too short or too broad.
- Offset bounds are not checked by individual read helpers; callers must avoid reading beyond `intel_rom_size()`.
- PCI mapping can fail and returns `NULL`; callers must handle constructor failure.

## Test/build signals

- Build coverage should include both SPI and PCI constructor paths.
- Runtime validation should confirm option ROM/VBT parsing works through both backends, `intel_rom_find()` locates known signatures, and `intel_rom_free()` unmaps PCI ROMs without leaks.
