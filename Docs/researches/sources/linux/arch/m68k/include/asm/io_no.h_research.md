# Research: sources/linux/arch/m68k/include/asm/io_no.h

## Purpose
Implements no-MMU and ColdFire-oriented raw I/O access, including special handling for the split between native-endian on-chip peripherals and little-endian external buses such as PCI.

## Important APIs/Data Structures
- Defines `iomem()`, raw access macros `__raw_read{b,w,l}` and `__raw_write{b,w,l}`, and optional wrappers `readw/readl/writew/writel`.
- Provides `__cf_internalio()` and `cf_internalio()` to distinguish internal peripheral ranges when `IOMEMBASE` is defined.

## Control Flow
- Access width helpers either return raw native-endian values or byte-swapped bus values depending on whether the target lies in internal I/O space.
- Additional PCI constants expose host-vs-bus translation windows when `CONFIG_PCI` is enabled.

## Dependencies
- Uses `asm/byteorder.h`, `asm/coldfire.h`, `asm/mcfsim.h`, `asm/kmap.h`, and `asm/virtconvert.h` depending on configuration.

## Integration Points
- Serves as the base I/O layer for non-MMU m68k and ColdFire drivers.
- Interacts directly with platform cache/MMIO mapping constants such as `IOMEMBASE` and `IOMEMSIZE`.

## Risks
- Endianness policy is subtle: built-in peripherals are native-endian but PCI-like buses are swapped, so misclassification causes hard-to-debug device faults.
- The code comment notes the 1:1 physical/virtual assumption for internal peripherals, which may not generalize if mappings change.

## Test/Build Signals
- Build signal is correct expansion of wrappers with and without `CONFIG_COLDFIRE` and `CONFIG_PCI`.
- Runtime validation should exercise both internal SoC registers and external bus devices to confirm swapping behavior.
