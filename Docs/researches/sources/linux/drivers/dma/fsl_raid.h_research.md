# Research: sources/linux/drivers/dma/fsl_raid.h

## Purpose
This header defines the Freescale RAID Engine register layout, descriptor formats, command descriptor blocks, per-channel/private runtime structures, and bitfield constants used by the RAID Engine DMA driver.

## Important APIs/Data Structures
- Global/job-ring register maps: `struct fsl_re_ctrl` and `struct fsl_re_chan_cfg`.
- Hardware command payloads: `struct fsl_re_move_cdb`, `struct fsl_re_xor_cdb`, `struct fsl_re_noop_cdb`, and `struct fsl_re_pq_cdb`.
- Compound and hardware descriptors: `struct fsl_re_cmpnd_frame` and `struct fsl_re_hw_desc`.
- Driver runtime state: `struct fsl_re_drv_private`, `struct fsl_re_chan`, and `struct fsl_re_desc`.
- Many bitfield macros define command opcodes, ring sizes, frame formatting, LIODN fields, and compound-frame encoding (`FSL_RE_CF_*`, `FSL_RE_CDB_*`, `FSL_RE_HWDESC_*`).

## Control Flow
This header shapes the RAID driver’s runtime model:
1. Probe maps `struct fsl_re_ctrl`, configures global mode/polynomial, and discovers job rings.
2. Per-channel setup programs a `struct fsl_re_chan_cfg` MMIO block and allocates inbound/outbound ring memory of `struct fsl_re_hw_desc`.
3. Prep functions in `fsl_raid.c` fill compound frames and one of the CDB structs, then point a hardware descriptor at the resulting frame block.
4. IRQ and dequeue logic compare returned `struct fsl_re_hw_desc` values against active software descriptors.

## Dependencies
- Big-endian MMIO/register interpretation is assumed by the use of `__be32` fields and corresponding `in_be32/out_be32` access in the implementation.
- DMAEngine integration depends on the async-tx and channel fields embedded in `struct fsl_re_desc` and `struct fsl_re_chan`.

## Integration Points
- Included directly by `fsl_raid.c`.
- Encodes the contract between Linux async_tx operations (`XOR`, `PQ`, `MEMCPY`) and the RAID Engine’s GenQ/GenQQ/Move commands.
- Exposes pool-sizing constants (`FSL_RE_CF_DESC_SIZE`, `FSL_RE_CF_CDB_SIZE`) that determine DMA allocation strategy in probe/resource paths.

## Risks
- The header is hardware-format heavy. Any struct-layout drift or incorrect endian handling would break the job ring protocol.
- Fixed maxima such as `FSL_RE_MAX_CHANS`, `FSL_RE_MAX_XOR_SRCS`, frame counts, and ring sizes are policy assumptions that may not generalize.
- The use of embedded CDBs after the compound-frame area means alignment and size constants must remain exactly consistent with the prep code.

## Test/Build Signals
- Build signal is successful compilation of `fsl_raid.c` using these definitions.
- Runtime signals include correct ring programming, correct outbound descriptor matching, and correct parity/memcpy offload behavior for async_tx clients.
