# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/wafl/wafl2_4_0_0_sh_mask.h

## Purpose

`wafl2_4_0_0_sh_mask.h` defines the bit positions and masks for the WAFL 2.4.0.0 `PCS_GOPX1_0_PCS_GOPX1_PCS_ERROR_STATUS` register. It is a generated-style ASIC register helper header: consumers use it to decode or compose the 32-bit PCS error-status value after reading the matching SMN address.

The header does not provide register addresses or executable behavior. Its role is to make link/PCS error bits readable by name instead of forcing driver code to hard-code numeric bit positions.

## Important APIs/Data Structures

There are no C functions, structs, enums, or variables. The public interface is the macro set guarded by `_wafl2_4_0_0_SH_MASK_HEADER`.

Each field has a `__SHIFT` macro and a `_MASK` macro. The single-bit status fields include `DataLossErr`, `TrainingErr`, `CRCErr`, `BERExceededErr`, `TxMetaDataErr`, replay-buffer parity, data parity, replay FIFO overflow/underflow, elastic FIFO overflow, deskew, startup-limit, flow-control init timeout, recovery timeout, ready-serial timeout/attempt, recovery-attempt, and recovery-relock-attempt errors.

`ClearBERAccum` is exposed as a bit at position `0x17`, and `BERAccumulator` occupies the high byte through mask `0xFF000000L`. Those two fields are important because they mix a clear/control-style bit and a multi-bit counter field into the same error-status register definition.

## Control Flow

This header has no runtime control flow. The compile-time usage pattern is:

1. Include this shift/mask header with the matching WAFL 2.4.0.0 address header.
2. Read `PCS_GOPX1_0_PCS_GOPX1_PCS_ERROR_STATUS` through the appropriate SMN/register access path.
3. Test individual errors with `value & <FIELD>_MASK`, or extract `BERAccumulator` with the mask and shift.
4. Write back only if the hardware specification expects a writable clear/control bit such as `ClearBERAccum`.

## Dependencies

The file has no include dependencies and depends only on the C preprocessor. Its functional dependency is the matching register-address definition in `wafl2_4_0_0_smn.h`, which provides `smnPCS_GOPX1_0_PCS_GOPX1_PCS_ERROR_STATUS`.

Consumers also depend on AMDGPU register access helpers that understand SMN addresses. The mask definitions are untyped numeric constants, so domain correctness must be supplied by the including driver code.

## Integration Points

This header integrates with WAFL/XGMI-style link diagnostics and RAS/error-reporting paths for hardware that exposes the WAFL 2.4.0.0 PCS GOPX1 error-status register. Code that logs link failures, clears BER accumulation, or classifies training/recovery failures would combine the SMN address macro with these field masks.

The naming convention mirrors generated AMD ASIC register headers: the address header identifies where the register lives, while this file identifies how to interpret the register value.

## Risks

The main risk is silent misdecode. A wrong shift or mask can label one hardware error as another, hide a real link problem, or clear the wrong bit if a write path uses these definitions.

`BERAccumulator` is an 8-bit field rather than a single flag; consumers must shift it down and avoid treating `0xFF000000L` as a boolean-only mask when reporting counts. `ClearBERAccum` may have side effects if written, so read-only diagnostic code should not blindly write a masked value back to the whole register.

The file is generation-specific. Mixing this WAFL 2.4.0.0 mask set with an address from another WAFL/XGMI revision can produce plausible-looking but incorrect diagnostics.

## Test/Build Signals

Build signals are limited to successful preprocessing and compilation in translation units that include the header. Because it contains only macros, there are no local unit tests.

Useful validation signals include register-map generation checks against the authoritative ASIC database, compile coverage from WAFL consumers, and runtime diagnostics on matching hardware showing sensible PCS error decoding, BER accumulator handling, and no unintended writes while clearing accumulated BER state.
