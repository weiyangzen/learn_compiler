# Research: sources/linux/drivers/comedi/drivers/jr3_pci.h

## Purpose
This header defines the MMIO-facing data layout and helper accessors for the JR3 PCI force-sensor driver. Its role is to make the board’s 16-bit DSP memory readable and writable from a 32-bit PCI-aligned host view.

## Important APIs/data structures
- `get_u16()`, `set_u16()`, `get_s16()`, and `set_s16()` are the key helper accessors that hide the 16-bit-on-32-bit-alignment mismatch.
- Enumerations describe vector-selection bits, warning bits, error bits, and transform link types used by the driver state machine.
- `struct raw_channel`, `struct force_array`, `struct six_axis_array`, `struct thresh_struct`, `struct le_struct`, and `struct intern_transform` describe major logical sections of sensor RAM.
- `struct jr3_sensor` is the central memory-map structure covering raw channels, filters, rates, offsets, command words, status/error fields, metadata, load envelopes, and transforms.
- `struct jr3_block` wraps per-processor firmware memory, sensor memory, and reset register layout.

## Control flow
This file does not execute control flow directly, but it shapes all control flow in `jr3_pci.c`. The driver uses the accessor helpers to write commands, transforms, full scales, and offsets into `struct jr3_sensor`, and it reads filtered data, errors, serial/model numbers, and firmware metadata through the same mapped structure. The layout also enables firmware download into `program_lo`/`program_hi` and board reset through `jr3_block.reset`.

## Dependencies
- Linux MMIO types and `readl()`/`writel()` semantics.
- Inclusion from `jr3_pci.c`; this header is not a standalone module.

## Integration points
- Directly consumed by `jr3_pci.c`.
- Defines the ABI between the host driver and the on-card DSP memory image.
- Supplies bit definitions used by the polling state machine and data validity checks.

## Risks
- The structures encode a hardware memory layout; any offset mistake would silently corrupt firmware download or sensor interaction.
- The accessors do not provide bounds checking or higher-level validation.
- Many comments document device semantics, but only part of the structure is actively used by the driver, so stale/untested fields could diverge from real hardware behavior.
- Because the layout is tightly packed around hardware-defined offsets, portability and refactoring flexibility are low.

## Test/build signals
- The header itself has no module registration or tests.
- Build correctness is indirectly checked by `jr3_pci.c` through `BUILD_BUG_ON(sizeof(struct jr3_block) != 0x80000)`, which is a strong signal that structure size and packing are critical.
- The extensive field comments serve as the primary maintenance aid and design documentation.
