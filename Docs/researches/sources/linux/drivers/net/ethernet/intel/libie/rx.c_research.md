# Research: sources/linux/drivers/net/ethernet/intel/libie/rx.c

## Purpose
`libie/rx.c` provides an Intel-specific packet-type lookup table that converts i40e/ice/iavf-style hardware packet type numbers into `struct libeth_rx_pt` metadata for O(1) Rx parsing and XDP RSS hash type reporting.

## Important APIs/Data Structures
- Exported data: `const struct libeth_rx_pt libie_rx_pt_lut[LIBIE_RX_PT_NUM]`.
- Macro constructors: `LIBIE_RX_PT()`, `LIBIE_RX_PT_UNUSED`, `LIBIE_RX_PT_L2`, `LIBIE_RX_PT_TS`, `LIBIE_RX_PT_L3`, and IPv4/IPv6/tunnel expansion macros.
- Supplementary XDP hash macros map packet type dimensions to `XDP_RSS_*` bits where generated names need defaults.
- Each LUT entry fills outer IP, fragmentation, tunnel type, tunnel endpoint protocol/fragmentation, inner protocol, payload layer, and hash type.

## Control Flow
There is no runtime control flow beyond array lookup by consumers. Preprocessor macros expand compact packet-type groups into table entries for L2, timestamp, L3, IPv4, IPv6, raw IP, IP-in-IP, GRE/NAT, GRE/NAT/MAC, and GRE/NAT/MAC/VLAN combinations.

## Dependencies
- Includes `<linux/net/intel/libie/rx.h>`.
- Depends on libeth packet-type enums and `struct libeth_rx_pt`.
- Imports the `LIBETH` namespace and exports in the `LIBIE` namespace.

## Integration Points
- Intel Ethernet drivers can index `libie_rx_pt_lut` with hardware packet type values and pass the parsed metadata to libeth/XDP Rx handling.
- Complements `libeth_rx_pt_gen_hash_type()` for cases where hash type is generated dynamically instead of precomputed.

## Risks
- Table ordering must match hardware packet type numbering; any off-by-one macro expansion changes packet classification.
- Unused entries intentionally zero-initialize; consumers must tolerate unknown or unsupported packet types.
- Hash type bits are precomputed from macro parameters and must stay aligned with XDP RSS semantics.

## Test/Build Signals
- Compile validates `LIBIE_RX_PT_NUM`, libeth enum names, and namespace import.
- Runtime signals include correct RSS hash type exposure, checksum/protocol decisions by consumers, and no out-of-bounds lookup for hardware packet types.
