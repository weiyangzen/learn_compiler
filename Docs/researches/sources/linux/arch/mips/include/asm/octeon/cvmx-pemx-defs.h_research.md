# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-pemx-defs.h

## Purpose
This header is a pure register-definition layer for the PEM PCIe endpoint/root-complex block on Octeon MIPS systems. It exposes CSR address macros and bitfield unions so higher-level PCIe initialization, BAR programming, config-space access, interrupt handling, and diagnostics code can manipulate PEM hardware without open-coded masks.

## Important APIs/data structures
- `CVMX_PEMX_*` macros compute CSR addresses from `block_id` and, for indexed tables, `offset`.
- `union cvmx_pemx_bar1_indexx`, `cvmx_pemx_bar2_mask`, and `cvmx_pemx_bar_ctl` describe BAR window programming fields such as address index, cache attributes, endianness swap, mask width, and BAR enable state.
- `union cvmx_pemx_cfg_rd` and `cvmx_pemx_cfg_wr` model the 32-bit config-space address/data transaction registers.
- `union cvmx_pemx_ctl_status` carries the main link/control knobs: link enable, retry counts, ECRC/LCRC inversion flags, power-management related bits, bus/device numbering, and policy bits.
- `union cvmx_pemx_dbg_info`, `cvmx_pemx_dbg_info_en`, `cvmx_pemx_diag_status`, `cvmx_pemx_bist_status`, and `cvmx_pemx_bist_status2` expose error state, debug latches, and memory self-test status.
- `union cvmx_pemx_int_enb`, `cvmx_pemx_int_enb_int`, and `cvmx_pemx_int_sum` define interrupt enables and summaries for PEM-local fault reporting.
- `union cvmx_pemx_p2n_bar{0,1,2}_start`, `cvmx_pemx_p2p_barx_start`, and `cvmx_pemx_p2p_barx_end` describe PCIe-to-native and peer BAR translation windows.
- `union cvmx_pemx_tlp_credits` and `cvmx_pemx_inb_read_credits` expose flow-control credit accounting.

## Control flow
There is no executable logic in this file. The effective control flow lives in consumers that typically:
1. Select a PEM instance with `block_id`.
2. Program BAR and translation-window CSRs through the `*_BAR*` unions.
3. Use `CVMX_PEMX_CFG_RD/WR` to issue config transactions.
4. Bring up the link and policy bits through `cvmx_pemx_ctl_status`.
5. Poll or clear `DBG_INFO`, `DIAG_STATUS`, `INT_SUM`, and BIST registers during bring-up or fault handling.

## Dependencies
- Assumes the Octeon CSR environment that provides `CVMX_ADD_IO_SEG`.
- Requires `<stdint.h>`-style 64-bit integer support and the compile-time `__BIG_ENDIAN_BITFIELD` convention used across Octeon headers.
- Does not include other headers directly, so consumers must already have CSR read/write helpers available.

## Integration points
- Higher-level PEM/PCIe driver code uses these unions for typed CSR reads and writes.
- Linux Octeon board or host-controller setup code will pair these definitions with generic `cvmx_read_csr` / `cvmx_write_csr` helpers.
- Config-space emulation, interrupt servicing, and address translation setup all depend on the exact field layout exposed here.

## Risks
- The header is model-specific and compactly encoded; using the wrong `block_id` or applying fields to the wrong silicon generation can program the wrong CSR bank.
- Endianness-sensitive bitfields mean any mismatch around `__BIG_ENDIAN_BITFIELD` will silently corrupt register interpretation.
- Many fields are reserved; writing nonzero values from stale code can trigger undefined hardware behavior.
- Debug and interrupt registers expose latched error state, so consumers must know whether registers are RW, W1C, or read-only from external documentation.

## Test/build signals
- Build signal: this file compiles as a declaration-only header and mainly fails when integer types or endianness macros are unavailable.
- Integration signal: successful consumers should be able to compile typed unions against CSR read/write code without manual masks.
- Runtime signal: link training, config reads/writes, interrupt delivery, and sane BIST/debug values are the practical validation points for these definitions.
