# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-address.h

## Purpose
This header defines the Octeon address-format model used by the Cavium SDK-derived code. It describes how virtual, physical, I/O, scratchpad, and DMA-window addresses are encoded and provides device-ID helpers for constructing I/O addresses.

## Important APIs/data structures
- Enumerations `cvmx_mips_xkseg_space_t`, `cvmx_add_win_dec_t`, `cvmx_add_win_dma_dec_t`.
- `union cvmx_addr_t` with multiple bitfield views:
  - generic virtual forms (`sva`, `suseg`, `sxkseg`, `sxkphys`)
  - physical views (`sphys`, `smem`, `sio`)
  - special windows (`sscr`, `sdma`)
  - DID-space helper view (`sfilldidspace`)
- Macros for segment/address synthesis: `CVMX_ADD_SEG32`, `CVMX_ADD_SEG`, `CVMX_ADD_IO_SEG`, `CVMX_ADDR_DIDSPACE`, `CVMX_ADDR_DID`, `CVMX_FULL_DID`.
- Device-ID constants such as `CVMX_OCT_DID_GMX0`, `CVMX_OCT_DID_PCI`, `CVMX_OCT_DID_IOB`, and composed DIDs like `CVMX_OCT_DID_TAG_CSR`.

## Control flow
There is no executable algorithm in the header. The intended flow is:
1. Construct a `cvmx_addr_t` or compose a 64-bit constant with the helper macros.
2. Fill the relevant fields for DRAM, I/O, scratchpad, or DMA window access.
3. Pass the resulting address to low-level SDK/kernel code that performs the actual load/store or command issue.

## Dependencies
- Relies on 64-bit integer and bitfield support.
- Semantics are specific to Octeon address decoding and its XKPHYS/user I/O enablement model.

## Integration points
- Used by Octeon board support, drivers, and any code derived from the Cavium executive that needs to form device or DMA addresses.
- Device-ID macros are likely shared with CSR and packet/tagging support code.

## Risks
- Bitfield layout is endian-dependent and the file maintains dual big-/little-endian struct forms; any mismatch with compiler bitfield rules would be disastrous.
- Comments note Octeon-I-specific decode behavior, so later families may diverge.
- The API is low-level and permissive, making it easy to form syntactically valid but semantically wrong addresses.

## Test/build signals
- Build signal is successful compilation on Octeon-targeted MIPS builds with the expected bitfield conventions.
- Runtime signals include correct device/DRAM address formation and successful access to scratchpad, DMA windows, and I/O devices.
