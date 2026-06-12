# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfp_net_debugdump.c

## Purpose
Implements ethtool firmware/debug dump support driven by a firmware-provided binary dump specification. It loads the `_abi_dump_spec` runtime symbol, calculates dump sizes for a requested level, and populates TLV-formatted dump buffers with CSR ranges, indirect ME CSRs, runtime symbols, hardware-info strings, firmware name, or error TLVs.

## Important APIs/Data Structures
- `nfp_net_dump_load_dumpspec()` reads the dump spec runtime symbol into `struct nfp_dumpspec`.
- `nfp_net_dump_calculate_size()` walks the selected dump level and predicts the ethtool dump length.
- `nfp_net_dump_populate_buffer()` writes the prolog and requested TLVs into the caller's buffer.
- Internal binary layouts include `struct nfp_dump_tl`, `nfp_dumpspec_csr`, `nfp_dump_csr`, `nfp_dump_rtsym`, `nfp_dump_prolog`, and `nfp_dump_error`.
- `enum nfp_dumpspec_type` defines supported spec/dump TLV kinds.

## Control Flow
The core traversal helper `nfp_traverse_tlvs()` validates TLV length/alignment and calls a visitor. Size calculation starts with a prolog size, finds TLVs whose type equals the requested dump flag, and accumulates output sizes per nested spec TLV. Dump population mirrors that traversal: it emits a prolog, then emits data TLVs or error TLVs for unsupported, malformed, missing, or failed reads.

## Dependencies
Uses ethtool dump structures, vmalloc/vfree, NFP runtime symbols, NFP hardware info, NFFW/MIP firmware naming, CPP/XPB reads, and NFP6000 indirect CSR helpers/constants.

## Integration Points
Ettool dump operations in the NFP app path call these functions to expose firmware dumps. Firmware integration is through `_abi_dump_spec`, runtime symbols, hardware info, and CPP/XPB address spaces. The output format is consumed by user space via ethtool dump data.

## Risks
The binary TLV structs require strict layout and endian handling; alignment mistakes change the user-visible dump format. Size calculation must match population exactly or ethtool buffers can be undersized or produce warnings. Indirect CSR reads modify CSR context selectors and can fail mid-range, so error offsets must be preserved accurately.

## Test/Build Signals
Compile signals include struct layout, `static_assert`, and missing NFP core symbols. Runtime signals include successful `ethtool --get-dump` length calculation, dump data starting with a prolog, error TLVs for unsupported/missing resources instead of crashes, and no length mismatch after `nfp_net_dump_populate_buffer()` updates `dump_param->len`.
