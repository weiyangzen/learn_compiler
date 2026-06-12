# Research: sources/linux/drivers/mtd/nand/raw/gpmi-nand/gpmi-regs.h

## Purpose
This header defines GPMI NAND controller register offsets and bitfield helpers. It is the hardware register contract used by `gpmi-nand.c` when resetting/configuring GPMI, deriving NAND bus timings, issuing DMA PIO command modes, enabling BCH transfers, and checking ready/busy status.

## Important APIs/Data Structures
- `HW_GPMI_CTRL0`, set/clear/toggle aliases, and fields for command mode, word length, chip select, address target, address increment, and transfer count.
- `HW_GPMI_ECCCTRL`, `HW_GPMI_ECCCOUNT`, `HW_GPMI_PAYLOAD`, and `HW_GPMI_AUXILIARY`: BCH/ECC transfer controls and DMA pointer registers.
- `HW_GPMI_CTRL1` fields for write delay, BCH mode, DLL, half-period, read delay, device reset, polarity, camera mode, and NAND/ATA mode.
- `HW_GPMI_TIMING0` and `HW_GPMI_TIMING1`: address/data setup/hold and busy timeout timing fields.
- `HW_GPMI_DATA`, `HW_GPMI_STAT`, and `HW_GPMI_DEBUG`: data access and SoC-specific ready/busy status locations.

## Control Flow
The header has no runtime control flow. Its macros are expanded by the GPMI driver to build register values in reset, timing, and DMA chain paths.

## Dependencies
- Uses `GPMI_IS_MX23(x)` to choose MX23 versus newer chip-select masks.
- Consumed by `gpmi-nand.c` along with memory-mapped I/O helpers.

## Integration Points
- DMA command-chain builders use `BF_GPMI_CTRL0_*` to encode WRITE, READ, and WAIT_FOR_READY PIO descriptors.
- Timing setup uses `BF_GPMI_TIMING0_*`, `BF_GPMI_TIMING1_BUSY_TIMEOUT()`, and `BF_GPMI_CTRL1_RDN_DELAY()`.
- ECC read/write paths use ECCCTRL buffer masks and BCH encode/decode command values.
- Ready/busy status differs between MX23 debug and MX28+ status register definitions.

## Risks
- Register field encodings vary by SoC generation; using the wrong `gpmi_nand_data` context in macros can corrupt chip-select or layout programming.
- The `BF_GPMI_CTRL0_LOCK_CS()` macro currently expands to zero, so any intended lock-chip-select behavior depends on hardware defaults or older design decisions.
- Timing fields are bounded only by masks; incorrect inputs can produce marginal NAND bus timings.

## Test/Build Signals
- Build verifies these macros match driver use sites and SoC helper availability.
- Hardware validation should inspect command PIO generation, timing register programming, BCH enable paths, ready/busy waits, and reset behavior on MX23, MX28, and MX6+ variants.
