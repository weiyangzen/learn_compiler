# Research: sources/linux/drivers/mmc/core/mmc_ops.h

## Purpose
`mmc_ops.h` declares the internal MMC command helper API used by the core MMC stack and provides the `unstuff_bits()` helper for decoding packed 128-bit card responses.

## Important APIs and Data Structures
- `enum mmc_busy_cmd` classifies busy-polling contexts: CMD6 switch, erase, HPI, extra single command, and generic I/O.
- Forward declarations cover `struct mmc_host`, `struct mmc_card`, and `struct mmc_command`.
- Function declarations expose card selection, idle/OCR/RCA setup, data command helpers, CID/CSD/EXT_CSD-capability helpers, SPI OCR/CRC operations, bus tests, switch/status/busy polling, BKOPS, CMDQ, and sanitize.
- `unstuff_bits(const u32 *resp, int start, int size)` extracts bitfields from MMC/SD R2 response words.

## Control Flow
- This header has no runtime control flow beyond `unstuff_bits()`.
- `unstuff_bits()` computes the response array word offset and shift from a bit index, pulls bits from one or two adjacent words, masks to the requested width, and returns the decoded value.

## Dependencies
- Includes `<linux/types.h>` for fixed-width types and booleans.
- Its function prototypes are implemented mostly in `mmc_ops.c`; `unstuff_bits()` is used by `mmc.c` and other decoders.

## Integration Points
- Included by `mmc.c`, `mmc_ops.c`, `mmc_test.c`, and other core files that need direct command transactions.
- The busy-command enum shapes behavior in `mmc_poll_for_busy()`.
- `unstuff_bits()` is foundational for CID/CSD parsing and any caller decoding packed MMC response fields.

## Risks
- `unstuff_bits()` assumes the MMC response word layout used by the Linux MMC core; changing it would affect all CID/CSD decoding.
- Prototype changes ripple through attach, block, test, and host tuning code.
- Busy enum values must remain aligned with `mmc_busy_cb()` switch handling in `mmc_ops.c`.

## Test and Build Signals
- Build failures appear immediately as missing prototypes or mismatched implementations.
- Runtime signals are indirect: correct CID/CSD values in sysfs, successful EXT_CSD switch paths, and busy polling that matches the operation class.
