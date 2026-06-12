# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-rnm-defs.h

## Purpose
`cvmx-rnm-defs.h` defines the CSR addresses and bitfield unions for the Octeon random number manager / entropy hardware block.

## Important APIs/data structures
- Address macros expose the RNM CSR set: `CVMX_RNM_CTL_STATUS`, `CVMX_RNM_BIST_STATUS`, `CVMX_RNM_EER_KEY`, `CVMX_RNM_EER_DBG`, and `CVMX_RNM_SERIAL_NUM`.
- `union cvmx_rnm_ctl_status` is the main control/status register with enable, reset, entropy-selection, expected-entropy, and key-lock/value bits.
- Variant layouts `cn30xx`, `cn50xx`, and `cn63xx` show model-specific field availability.
- `union cvmx_rnm_bist_status` reports memory/logic BIST results.
- `union cvmx_rnm_eer_key`, `union cvmx_rnm_eer_dbg`, and `union cvmx_rnm_serial_num` expose raw 64-bit data words.

## Control flow
- This header itself contains no executable logic; the expected flow is read/modify/write against `CTL_STATUS`, optionally poll `BIST_STATUS`, and consume raw data from the debug/key/serial CSRs.
- Model selection happens outside this header by choosing the appropriate union view for the active chip family.

## Dependencies
- Assumes `CVMX_ADD_IO_SEG()` is already available from `cvmx.h` or an equivalent includer.
- Uses standard 64-bit integer types and endianness guards.

## Integration points
- Consumed by Octeon platform code and feature-detection logic; `octeon-feature.h` includes this file because key-memory and crypto-related logic may depend on RNM presence or behavior.
- Runtime code pairs these unions with `cvmx_read_csr()` / `cvmx_write_csr()` from `cvmx.h`.

## Risks
- The same CSR has different valid fields on different families, so using the generic `s` view blindly can misinterpret hardware.
- `eer_lck` and `eer_val` imply one-way or security-sensitive state; accidental writes could permanently change behavior until reset.
- BIST-only fields do not tell the caller how to recover; platform code must define the failure policy.

## Test/build signals
- Header-only register definitions; successful build depends on the includer providing `CVMX_ADD_IO_SEG` and integer typedefs.
- No local self-test exists here; validation normally comes from CSR read/write code and hardware bring-up sequences.
- I did not execute any RNM hardware test or kernel build for this task.
