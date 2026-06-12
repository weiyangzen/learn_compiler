# Research: sources/linux/drivers/scsi/nsp32_io.h

## Purpose
`nsp32_io.h` defines inline low-level I/O helpers for NinjaSCSI-32Bi/UDE registers. It abstracts byte/word/dword port I/O, memory-mapped I/O, indexed register access, and FIFO block transfers used by the PCI/CardBus driver.

## Important APIs/Data Structures
- `nsp32_write1/read1`, `nsp32_write2/read2`, and `nsp32_write4/read4` wrap `outb/inb`, `outw/inw`, and `outl/inl`.
- `nsp32_mmio_write*/read*` access mapped register windows at `base + NSP32_MMIO_OFFSET + index` and perform endian conversion for 16/32-bit MMIO.
- `nsp32_index_read*` and `nsp32_index_write*` select an indexed register through `INDEX_REG`, then access `DATA_REG_LOW` and `DATA_REG_HI`.
- `nsp32_multi_read4/write4` and FIFO helpers wrap `insl/outsl` for bulk FIFO movement.

## Control Flow
Each helper is a direct register transaction. Indexed helpers first write the desired ASIC index, then perform the data read/write. The 32-bit indexed I/O helper splits or combines high/low 16-bit halves. FIFO helpers delegate to repeated string I/O instructions.

## Dependencies
The header depends on register macros from `nsp32.h`, Linux/architecture I/O primitives, and endian helpers such as `cpu_to_le16`, `le16_to_cpu`, `cpu_to_le32`, and `le32_to_cpu`.

## Integration Points
`nsp32.c` uses these helpers throughout probe, hardware initialization, command selection, interrupt handling, EEPROM bit-banging, bus reset, and debug register dumping. `nsp32_debug.c` also uses the read helpers for snapshots.

## Risks
- MMIO helpers cast integer addresses to pointer types rather than consistently using `void __iomem *`, which is legacy style and can trigger sparse/build warnings.
- Some indexed reads may clear or latch hardware state depending on the underlying register; callers must know register semantics.
- Endian conversion is applied to MMIO but not port I/O, matching typical bus behavior but requiring hardware assumptions to remain true.

## Test/Build Signals
Compile success proves the register macro dependencies resolve. Runtime validation is indirect: stable device initialization, correct interrupt decoding, successful FIFO/SG programming, and no endian-related register corruption on big-endian platforms.
