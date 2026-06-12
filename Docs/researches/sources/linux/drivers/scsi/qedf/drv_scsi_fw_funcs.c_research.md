# Research: sources/linux/drivers/scsi/qedf/drv_scsi_fw_funcs.c

## Purpose
`drv_scsi_fw_funcs.c` provides generic SCSI scatter/gather helper routines used by the QEDF firmware context builders. It classifies slow SGLs and copies SGL metadata plus a small cached prefix of SGEs into firmware-visible context structures.

## Important APIs/Data Structures
- `SCSI_NUM_SGES_IN_CACHE` limits cached SGE copying to four entries.
- `scsi_is_slow_sgl()` returns true when the SGL has more than the firmware slow-SGL threshold and contains a small middle SGE.
- `init_scsi_sgl_context()` fills `struct scsi_sgl_params` with SGL physical address, total length, and SGE count, then copies up to four `struct scsi_sge` entries into `struct scsi_cached_sges`.

## Control Flow
`scsi_is_slow_sgl()` is a direct boolean check against `SCSI_NUM_SGES_SLOW_SGL_THR` and `small_mid_sge`. `init_scsi_sgl_context()` computes how many SGEs to cache, writes little-endian physical address/length/count fields into the context SGL params, then iterates over the cached entries and copies each SGE address and length with little-endian conversion.

## Dependencies
- Includes `drv_scsi_fw_funcs.h`.
- Relies on QED storage/FCoE common HSI types such as `struct scsi_sgl_params`, `struct scsi_cached_sges`, `struct scsi_sge`, `struct regpair`, and threshold constants.
- Uses endian conversion helpers.

## Integration Points
- Used by `drv_fcoe_fw_funcs.c` for FCoE read/write and midpath task setup.
- Built into the aggregate QEDF driver by the sibling Makefile.
- Provides shared SGL encoding semantics for any QEDF firmware helper that needs SCSI SGL context initialization.

## Risks
- The function assumes `sgl_task_params->sgl` is valid when `num_sges` is nonzero; callers must validate allocation and mapping.
- Only the first four SGEs are cached in context; firmware must follow the physical SGL address for the rest.
- Endianness and threshold constants must match firmware HSI expectations.
- Incorrect `small_mid_sge` classification can force the wrong fast/slow SGL mode in higher-level FCoE task setup.

## Test/Build Signals
- Build signals include successful type checking against QED common storage headers.
- Unit-style checks can verify slow-SGL classification and correct little-endian context population for zero, fewer-than-four, exactly-four, and more-than-four SGE lists.
- Integration signals are correct QEDF data transfer behavior for small, fragmented, and large scatter/gather I/O.
