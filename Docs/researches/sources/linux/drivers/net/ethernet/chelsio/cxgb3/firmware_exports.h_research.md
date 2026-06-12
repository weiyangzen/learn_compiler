# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb3/firmware_exports.h

## Purpose

This header publishes firmware-facing constants for Chelsio T3 work requests, queue ranges, TID ranges, and firmware version encoding. It is a shared vocabulary between host driver code and the firmware/CPL work-request formats.

## Important APIs and Data Structures

- `FW_WROPCODE_*` constants identify work request opcodes for forwarding, bypass, tunnel packets, ULP TX operations, offload connection commands, RDMA/iWARP commands, management commands, and SGE egress-context read responses.
- `FW_MNGTOPCODE_PKTSCHED_SET` identifies the packet scheduler management operation used by `cxgb3_main.c`.
- `FW_WR_SIZE`, `FW_T3_WR_NUM`, `FW_N3_WR_NUM`, and `FW_WR_NUM` describe maximum work-request size and outstanding host work requests.
- `FW_TUNNEL_*`, `FW_CTRL_*`, `FW_OFLD_*`, `FW_RI_*`, and `FW_RX_PKT_*` define firmware queue counts, SGE egress-context base indices, and TID/token bases.
- `FW_WRC_NUM` calculates the number of firmware work request contexts.
- `S_`, `M_`, `V_`, and `G_` macros for `FW_VERSION_TYPE`, `FW_VERSION_MAJOR`, `FW_VERSION_MINOR`, and `FW_VERSION_MICRO` encode and decode the firmware version word.

## Control Flow

The header has no functions. Its constants are consumed when code builds work requests or interprets firmware version fields. For example, `cxgb3_main.c` populates management packet-scheduler WRs with `FW_WROPCODE_MNGT`, offload code builds TID release and abort replies with offload opcodes, and L2T/SMT writes use `FW_WROPCODE_FORWARD`.

## Dependencies

This file has no includes and is intentionally macro-only. It depends on consumers using the local CPL and SGE work-request structures consistently with these numeric firmware contracts.

## Integration Points

- `cxgb3_main.c` uses firmware opcodes for SMT/L2T/RTE initialization, packet scheduler management commands, firmware version strings, and ethtool driver-info version decoding.
- `cxgb3_offload.c` uses offload and RDMA opcodes for TID releases and abort replies.
- `l2t.c` uses `FW_WROPCODE_FORWARD` when issuing `CPL_L2T_WRITE_REQ`.
- `cxgb3_offload.h` exposes `FW_WR_NUM`-backed offload limits through control APIs implemented in `cxgb3_offload.c`.

## Risks

- These numeric constants are ABI-like firmware contracts; an incorrect value can silently send malformed work requests to hardware.
- The typo-like macro names `FW_WROPOCDE_*` are part of the local API as written; renaming them without updating users would break builds.
- Queue/TID base constants must remain aligned with firmware allocation rules. Changing one range without adjusting related counts can overlap control, tunnel, RI, and RX-packet contexts.
- Version field widths are fixed; consumers must avoid values exceeding masks.

## Test and Build Signals

Compile signals include successful construction of all CPL/work-request users. Runtime signals include successful firmware load/version reporting, packet-scheduler binding, TID release processing, L2T/SMT/RTE write replies without firmware errors, and offload/RDMA setup paths that receive expected completions.
