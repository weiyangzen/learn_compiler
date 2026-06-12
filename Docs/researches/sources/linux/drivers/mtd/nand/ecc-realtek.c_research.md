# Research: sources/linux/drivers/mtd/nand/ecc-realtek.c

## Purpose

This file implements the Realtek RTL93xx hardware ECC engine as an on-host NAND ECC provider. It supports the vendor BCH layout used by known RTL93xx systems while exposing the generic NAND ECC engine operations.

## Important APIs/Data Structures

- `struct rtl_ecc_engine` owns the device, generic `nand_ecc_engine`, mutex, DMA buffer/address, and regmap.
- `struct rtl_ecc_ctx` stores the Realtek engine pointer, request-tweaking context, number of 512-byte steps, BCH mode, strength, and parity size.
- `rtl_ecc_engine_ops` provides the generic ECC `init_ctx`, `cleanup_ctx`, `prepare_io_req`, and `finish_io_req` callbacks.
- `rtl_ecc_ooblayout_ops` places free/tag bytes first and parity bytes after all step free areas.
- Hardware constants define the allowed 2048-byte page, at least 64-byte OOB, BCH6 strength, 512-byte step, six free bytes, and BCH parity sizes.

## Control Flow

- Probe maps registers, initializes a regmap and mutex, allocates a noncoherent DMA buffer, fills the ECC engine descriptor, registers it as an on-host hardware engine, and stores driver data.
- Context initialization validates that the NAND geometry and user ECC settings are exactly supported, allocates the per-NAND context, installs the OOB layout, fills the effective ECC configuration, and initializes request tweaking.
- For ECC writes, `prepare_io_req` expands partial requests, then runs the hardware encoder once per step to generate parity in OOB.
- For ECC reads, `finish_io_req` runs the decoder per step, updates corrected/failed stats, and falls back to `nand_check_erased_ecc_chunk` when erased chunks produce decode errors.
- Removal unregisters the hardware ECC engine and frees the DMA buffer.

## Dependencies

- Uses generic NAND ECC APIs, MTD OOB layout helpers, DMA mapping APIs, regmap MMIO, platform devices, mutexes, and OF matching.
- Registers through `nand_ecc_register_on_host_hw_engine`.
- Depends on device-tree compatible `realtek,rtl9301-ecc`.

## Integration Points

- NAND nodes must request an on-host ECC engine with `algo=bch`, `strength=6`, `placement=oob`, and `step-size=512`.
- The OOB layout protects the first two bad-block indicator bytes inside the first free/tag area.
- The generic NAND ECC core calls this engine through `nand_ecc_prepare_io_req` and `nand_ecc_finish_io_req`.

## Risks

- The implementation intentionally accepts only a narrow geometry and ECC configuration; other RTL modes are rejected to preserve vendor-layout compatibility.
- The hardware buffer is shared across NAND devices and serialized by a mutex.
- Active polling waits up to a large timeout despite comments about typical microsecond runtimes.
- Erased pages need special handling because the hardware may report failures for all-one chunks.
- The source snapshot contains a duplicated data assignment in `rtl_ecc_prepare_io_req`, which is low functional risk but should be compile/review checked.

## Test/Build Signals

- Build signal: `CONFIG_MTD_NAND_ECC_REALTEK` should build a platform driver named `rtl-nand-ecc-engine`.
- Probe signal: valid MMIO and DMA allocation should register the on-host ECC engine.
- Configuration signal: unsupported page size, OOB size, algorithm, strength, placement, or step size should return `-EINVAL`.
- Runtime signal: per-step encode/decode should update OOB parity and `mtd->ecc_stats`; erased-page reads should be accepted via erased-chunk checking.
