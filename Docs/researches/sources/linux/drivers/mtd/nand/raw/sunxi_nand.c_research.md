# Research: sources/linux/drivers/mtd/nand/raw/sunxi_nand.c

## Purpose

`sunxi_nand.c` implements the Allwinner/Sunxi raw NAND controller for A10, A23, and H616-style variants. It supports multiple NAND child nodes, controller-specific hardware ECC, optional randomization, PIO or DMA page transfers, variant-specific register maps, and SDR timing configuration.

## Important APIs/Data Structures

- `struct sunxi_nfc` is the controller: base NAND controller, register base, AHB/module/ECC/MBUS clocks, reset, assigned-CS bitmap, chip list, completion, optional DMA channel, and `sunxi_nfc_caps`.
- `struct sunxi_nand_chip` wraps `nand_chip` with per-chip timing, clock rate, ECC register value, optional variable user-data lengths, and a flexible array of CS/RB selections.
- `struct sunxi_nfc_caps` describes variant features: MDMA support, 512-byte ECC block support, extra clocks, register offsets, randomizer masks, ECC masks, supported strengths, user-data length table, max ECC steps, and SRAM size.
- `sunxi_nand_controller_ops` provides attach/detach, timing setup, and `exec_op`.
- OOB layout is step-based: each step has user data and ECC bytes; the first two user-data bytes are reserved for bad-block markers.

## Control Flow

Probe maps registers, gets clocks and reset, resets the controller, disables interrupts, requests the IRQ, initializes optional DMA, stores driver data, and initializes all child NAND chips. Each child parses one or more `reg` chip-selects plus optional `allwinner,rb` ready/busy lines, defaults ECC to on-host, scans the chip, registers MTD, and is linked into the controller list.

Generic NAND operations use `sunxi_nfc_exec_op()`. The selected chip configures CE/RB, page size, timing, and module clock. Operations are parsed into controller command bits, address registers, optional SRAM data movement, and wait flags. If no RB line is available, wait-ready uses `nand_soft_waitrdy()`.

Hardware ECC attach validates/derives ECC size and strength, prefers 1024-byte chunks when possible, chooses a supported strength from the variant table, computes even ECC bytes, optionally maximizes variable user-data lengths, installs OOB layout and ECC callbacks, and builds the `NFC_REG_ECC_CTL` value.

Page reads/writes can run through PIO chunk helpers or DMA helpers. Both paths enable ECC, configure user-data length, configure/enable randomization when required, transfer page chunks, read ECC status and pattern-detection registers, handle erased pages with `nand_check_erased_ecc_chunk()`, update MTD ECC stats, and handle extra OOB bytes.

## Dependencies

- Raw NAND, MTD, OF, platform driver, clocks, reset controls, IRQ completions, DMAEngine, scatterlist, bitfield helpers, and IO polling.
- Variant match data for `allwinner,sun4i-a10-nand`, `allwinner,sun8i-a23-nand-controller`, and `allwinner,sun50i-h616-nand-controller`.
- The NAND core's ECC requirements, maximize-strength flag, subpage read support, and randomization flag `NAND_NEED_SCRAMBLING`.

## Integration Points

- Device tree child nodes model NAND chips and chip-selects. The controller rejects duplicate CS assignments and invalid CS values above 7.
- The timing callback computes per-chip `timing_cfg`, `timing_ctl`, and module clock rate from SDR timings, then selection applies those cached values.
- DMA is optional on A10-style controllers and replaced by MBUS DMA mode on variants with `has_mdma`.
- The randomizer integrates with both data and bad-block marker handling, including explicit BBM randomize/de-randomize for the first ECC step.

## Risks

- OOB layout is tightly coupled to controller user-data registers and ECC byte placement. Changing user-data length logic can corrupt BBM, ECC, or free OOB exposure.
- Randomization changes both page data and bad-block marker interpretation; raw fallback paths must keep the randomizer state correct.
- Some DMA paths intentionally fall back to PIO, and TODOs note missing DMA support for raw and extra-OOB accesses.
- ECC maximize-strength behavior has legacy compatibility handling that intentionally subtracts bytes differently for old variants.
- Timing setup encodes several hardware limitations and empirical clock-rate behavior; incorrect clock rounding or EDO selection can break data sampling.
- Multiple child support shares one controller and assigned-CS bitmap, so cleanup must unregister all initialized chips on partial failure.

## Test/Build Signals

- Build requires raw NAND/MTD, OF, clocks, reset, DMAEngine, and Allwinner clock/reset platform support.
- Tests should cover all three capability sets, child parsing with multiple CS and optional RB, duplicate-CS rejection, timing setup check-only and apply paths, PIO and DMA page read/write, subpage reads/writes, randomizer-enabled pages, erased-page ECC checks, OOB layout/free regions, and cleanup after partial child initialization.
- Runtime signals include reset timeouts, wait-event timeouts, unsupported ECC strength/block-size errors, DMA request warnings, and MTD ECC corrected/failed counters.
