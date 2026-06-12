# Research: sources/linux/drivers/ata/sata_promise.h

## Purpose

`sata_promise.h` is a small companion header for the Promise SATA driver. It does not define a standalone subsystem; instead it centralizes the packet-format encoding logic used by `sata_promise.c` when that driver submits DMA and no-data ATA or ATAPI work to Promise controllers through their packet engine. Its role is to turn libata taskfile state into the controller-specific byte stream that the hardware consumes.

## Important APIs And Data Structures

- `enum pdc_packet_bits` defines the controller-specific bit encodings for packet headers, packet footer termination, register addressing helpers, and the special control sequences used to clear BSY or wait for DRDY.
- `pdc_pkt_header()` builds the common packet prefix. It sets protocol flags from `struct ata_taskfile`, stores the scatter-gather table DMA address, emits device-select and device-control register writes, and returns the next free byte offset.
- `pdc_pkt_footer()` appends the optional device register write and always appends the final command-register write with the end-of-packet marker.
- `pdc_prep_lba28()` serializes ATA taskfile register writes for LBA28 commands into the packet buffer.
- `pdc_prep_lba48()` performs the same job for LBA48 commands, including HOB values.

The key data structure here is not a new struct but the reused libata `struct ata_taskfile`. Every helper interprets fields such as `protocol`, `flags`, `feature`, `nsect`, `lbal`, `lbam`, `lbah`, `hob_*`, `device`, `ctl`, and `command` and writes them into a raw `u8 *buf` packet image. The other critical value passed through the header is the DMA address of the BMDMA PRD table, represented as `dma_addr_t sg_table`.

## Control Flow

The header’s helpers are intended to be called in a strict sequence from the low-level driver:

1. `pdc_pkt_header()` chooses the packet header flags from the taskfile protocol. It currently expects `ATA_PROT_DMA` or `ATA_PROT_NODATA` and intentionally crashes with `BUG()` for anything outside that contract.
2. The caller chooses either `pdc_prep_lba28()` or `pdc_prep_lba48()` depending on `ATA_TFLAG_LBA48`.
3. `pdc_pkt_footer()` terminates the register stream by appending the final command write and end marker.

That sequencing is visible in `sata_promise.c:pdc_qc_prep()`, which builds Promise packet commands for normal ATA DMA and no-data commands. The header itself contains no looping, probing, or interrupt logic; it is purely packet serialization used on the command submission path.

## Dependencies

- `<linux/ata.h>` provides `struct ata_taskfile`, ATA protocol constants, register-number constants such as `ATA_REG_*`, and taskfile flags such as `ATA_TFLAG_WRITE`, `ATA_TFLAG_DEVICE`, and `ATA_TFLAG_LBA48`.
- Endianness helpers such as `cpu_to_le32()` are used because some packet fields are written as little-endian 32-bit values.
- The routines assume Promise packet-buffer layout rules that are defined only implicitly by the driver and hardware contract.

## Integration Points

- `sata_promise.c` includes this header and uses these helpers inside `pdc_qc_prep()` to build controller packets in `struct pdc_port_priv::pkt`.
- The produced buffer is later submitted by `pdc_packet_start()` through the per-port `PDC_PKT_SUBMIT` MMIO register.
- The header shares the same register-model assumptions as the driver’s ATAPI path, though ATAPI packet construction is implemented separately in `pdc_atapi_pkt()` rather than through these inline helpers.

## Risks

- The helpers rely on tight protocol assumptions. Unsupported `tf->protocol` values trigger `BUG()`, so any caller drift or future protocol extension would cause a hard failure rather than a graceful rejection.
- The packet format is positional and byte-oriented. Any off-by-one mistake in the caller’s buffer offset handling would corrupt the command stream sent to hardware.
- `pdc_pkt_header()` truncates the scatter-gather DMA address to a 32-bit little-endian field when writing `buf32[1]`, which matches the Promise packet format but couples the header to the controller’s DMA addressing limitation.
- The helpers do not validate taskfile semantic correctness. They assume the caller already chose the right register variant and protocol mode.

## Test/Build Signals

- This header is compiled only through `sata_promise.c`; there is no independent build target.
- Its correctness is exercised indirectly when Promise controllers execute DMA and no-data ATA commands successfully.
- Failure signals would appear as malformed command submission, unexpected device errors, or controller-side packet loading faults reported by the driver’s interrupt and error-handling paths.
- Because it contains inline helpers and `BUG()` assertions, compile-time coverage is easy, but runtime validation requires exercising both LBA28 and LBA48 Promise command paths on supported hardware.
