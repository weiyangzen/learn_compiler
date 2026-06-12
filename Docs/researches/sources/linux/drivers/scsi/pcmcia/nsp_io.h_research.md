# Research: sources/linux/drivers/scsi/pcmcia/nsp_io.h

## Purpose
`nsp_io.h` provides inline I/O primitives for the 16-bit PCMCIA NinjaSCSI driver. It wraps base and indexed register I/O, FIFO block transfers in 8/16/32-bit port modes, and 32-bit memory-mapped FIFO access.

## Important APIs/Data Structures
- `nsp_write()` and `nsp_read()` wrap byte port I/O.
- `nsp_index_write()` and `nsp_index_read()` select indexed ASIC registers through `INDEXREG` and `DATAREG`.
- `nsp_fifo8_read/write`, `nsp_fifo16_read/write`, and `nsp_fifo32_read/write` wrap string I/O to `FIFODATA`.
- `nsp_mmio_*` helpers perform byte MMIO register access and looped 32-bit FIFO reads/writes.

## Control Flow
Each helper performs a small fixed sequence: direct I/O helpers address `base + index`; indexed helpers write the register number then access the data register; FIFO helpers delegate to `insb/insw/insl` or `outsb/outsw/outsl`; MMIO FIFO helpers loop `readl()`/`writel()` for each 32-bit word.

## Dependencies
The header depends on register macros from `nsp_cs.h` and architecture I/O primitives. MMIO helpers assume a mapped memory window based on `NSP_MMIO_OFFSET`.

## Integration Points
`nsp_cs.c` uses these helpers in hardware initialization, arbitration, interrupt handling, data transfer, message handshakes, FIFO counting, reset, and PCMCIA MMIO transfer modes.

## Risks
- MMIO helper signatures mix `unsigned long` and `unsigned int` base types; callers must pass the MMIO base, not the I/O port base.
- Looped MMIO FIFO helpers use plain pointer casts rather than `void __iomem *` annotations.
- No bounds checks exist; correctness depends on PCMCIA resource sizing and selected transfer count.

## Test/Build Signals
Build success validates macro availability and type compatibility. Runtime signals include successful IO8/IO32/MEM32 transfers, stable FIFO counters, and no data corruption when switching burst modes.
