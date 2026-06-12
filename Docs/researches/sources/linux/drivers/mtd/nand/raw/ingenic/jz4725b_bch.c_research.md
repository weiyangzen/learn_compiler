# Research: sources/linux/drivers/mtd/nand/raw/ingenic/jz4725b_bch.c

## Purpose
This file implements the Ingenic JZ4725B BCH hardware ECC engine as a platform driver. It plugs into the common Ingenic ECC layer by supplying `ingenic_ecc_ops` for BCH encode and decode operations.

## Important APIs/Data Structures
The file is register-centric: `BCH_BHCR`, `BCH_BHCNT`, `BCH_BHDR`, `BCH_BHPAR0`, `BCH_BHERR0`, and `BCH_BHINT` define control, count, data, parity, error-location, and interrupt/status access. The operation table `jz4725b_bch_ops` provides `jz4725b_bch_disable()`, `jz4725b_calculate()`, and `jz4725b_correct()` to the common ECC layer. `struct ingenic_ecc_params` supplies BCH block size, parity bytes, and strength.

## Control Flow
`jz4725b_calculate()` locks the shared ECC mutex, resets the BCH engine for encoding, streams `params->size` bytes into `BCH_BHDR`, waits for `BCH_BHINT_ENCF`, reads parity bytes from `BCH_BHPAR0`, disables the engine, and unlocks. `jz4725b_correct()` resets for decoding, writes data and stored ECC bytes into the hardware, waits for `BCH_BHINT_DECF`, handles all-zero/all-0xff shortcuts, returns `-EBADMSG` for uncorrectable data, and flips each reported bit in the data buffer.

`jz4725b_bch_reset()` validates hardware count-register limits, selects 4-bit versus 8-bit correction with `BCH_BHCR_BSEL`, selects encode or decode, initializes the engine, and writes encode/decode byte counts.

## Dependencies
The file depends on the local common ECC probe helper, mutex stored in `struct ingenic_ecc`, memory-mapped I/O, `readl_relaxed_poll_timeout()`, and platform OF matching. It does not implement its own probe allocation; the platform driver uses `ingenic_ecc_probe` directly.

## Integration Points
The compatible string is `ingenic,jz4725b-bch`, whose match data points to `jz4725b_bch_ops`. The main Ingenic NAND controller obtains this engine through its ECC phandle and calls it through `ingenic_ecc_calculate()` and `ingenic_ecc_correct()`.

## Risks
Correction flips bits at `buf[bit >> 3]` without independently checking that the reported bit lies inside `params->size`; it trusts the hardware status. Only the strength modes expressible through `BCH_BHCR_BSEL` are supported. Timeout is fixed at 100 ms, and failures rely on polling rather than interrupts. All-0 and all-0xff handling suppresses correction, which matches erased or blank data assumptions but should be tested with marginal ECC bytes.

## Test/Build Signals
Build the `jz4725b-bch` module or built-in driver and verify OF match data reaches `ingenic_ecc_probe()`. Runtime checks should cover 4-bit and 8-bit parameter sets, invalid count limits, encode parity generation, correctable bitflips, uncorrectable failures, and timeout behavior.
