# Research: sources/linux/drivers/ata/libata-pata-timings.c

## Purpose
`libata-pata-timings.c` is a small helper module that translates ATA/ATAPI timing requirements for legacy PATA transfer modes into controller-programmable timing counts. It centralizes the static timing table for PIO, SWDMA, MWDMA, and UDMA modes and exposes helpers that libata host drivers can use when they need to derive chipset timing registers from device capabilities.

## Important APIs/Data Structures
- `static const struct ata_timing ata_timing[]`: canonical timing table indexed by transfer mode constants such as `XFER_PIO_4`, `XFER_MW_DMA_2`, and `XFER_UDMA_6`. Each row carries setup, active, recovery, cycle, and UDMA timing fields in nanoseconds.
- `ata_timing_merge(const struct ata_timing *a, const struct ata_timing *b, struct ata_timing *m, unsigned int what)`: exported helper that merges two timing descriptions by taking the max value for each selected field mask. This is the main composition primitive when a controller must satisfy both device and bus-side constraints.
- `ata_timing_find_mode(u8 xfer_mode)`: exported lookup helper that scans the timing table and returns the matching row for a transfer mode, or emits `WARN_ONCE` if the mode is unsupported.
- `ata_timing_compute(struct ata_device *adev, unsigned short speed, struct ata_timing *t, int T, int UT)`: exported end-to-end timing calculator. It starts from the standard table, folds in IDENTIFY-derived drive extensions, quantizes nanoseconds into bus-clock units, merges in PIO fallback requirements for DMA/UDMA modes, and repairs cycle arithmetic if rounding made the result inconsistent.
- `ata_timing_quantize(...)`: internal helper that converts timing values into clock counts using `T` for normal timings and `UT` for UDMA timing.

## Control Flow
The file is table-driven. Most callers enter through `ata_timing_compute()`, which first resolves the requested transfer mode using `ata_timing_find_mode()`. It copies the standard row into the output structure, then consults `adev->id` to apply EIDE/CFA-reported extended PIO or MWDMA cycle constraints. After that it quantizes the nanosecond values into controller clock units.

For DMA and UDMA speeds, the function recursively computes timings for `adev->pio_mode` and merges them into the result so that controllers still satisfy slow-path PIO commands such as `IDENTIFY` and `SMART`. The final stage adjusts `active`/`recover` and `act8b`/`rec8b` pairs so their sums meet the computed cycle values, then corrects any quantization-induced underrun.

`ata_timing_merge()` is a reusable helper rather than a full workflow entry point. It just enforces a "most restrictive timing wins" policy across selected fields.

## Dependencies
- Public libata types and constants from `<linux/libata.h>`, especially `struct ata_timing`, `struct ata_device`, `ATA_ID_*`, `ATA_TIMING_*`, and `XFER_*`.
- Kernel utility helpers from `<linux/kernel.h>` such as `max()`, `memcpy()`, `memset()`, and `WARN_ONCE()`.
- Device capability helpers like `ata_id_is_cfa()` and the ATA IDENTIFY word layout embodied in `adev->id`.

## Integration Points
- Exported symbols indicate this file is meant to be reused by low-level PATA host drivers when programming chipset timing registers.
- `ata_timing_compute()` bridges high-level libata device state (`adev->pio_mode`, IDENTIFY data) to hardware-facing timing counts.
- `ata_timing_find_mode()` and `ata_timing_merge()` support drivers that need partial lookup/merge logic instead of the full compute path.

## Risks
- The table is static and assumes the standardized transfer mode definitions remain aligned with the rest of libata. Unsupported or newly introduced transfer mode constants will only surface at runtime through `WARN_ONCE()` and a `NULL` return.
- The recursive PIO merge means `adev->pio_mode` must already be valid for DMA/UDMA computations. Bad device state can cascade into incorrect merged timings.
- Quantization and post-fixup arithmetic are conservative, but chipset drivers still need to map the resulting counts into their own register semantics correctly.

## Test/Build Signals
- The file exports `ata_timing_merge`, `ata_timing_find_mode`, and `ata_timing_compute`, so successful builds must satisfy any external callers in libata host drivers.
- There are no dedicated self-tests here; confidence comes from widespread build and runtime use in PATA controller drivers plus the runtime `WARN_ONCE()` signal for unknown transfer modes.
- The logic is deterministic and side-effect free apart from warnings, which makes it amenable to unit-style validation if a dedicated kernel test harness were added elsewhere.
