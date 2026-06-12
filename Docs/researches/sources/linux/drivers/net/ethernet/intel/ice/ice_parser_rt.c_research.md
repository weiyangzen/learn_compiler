# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_parser_rt.c

## Purpose

`ice_parser_rt.c` implements the packet-time software parser runtime. It resets parser registers from metadata-init state, copies packet bytes into the runtime window, builds Boost and parse graph keys, executes selected ALU and parse graph actions, records markers/protocol offsets, resolves PTYPE and flags, and emits `struct ice_parser_result`.

## Important APIs/Data Structures

- `ice_parser_rt_reset()` initializes `struct ice_parser_rt` from parser metadata table entry 0.
- `ice_parser_rt_pktbuf_set()` copies packet bytes into the bounded runtime buffer and refreshes the header-vector GPR window.
- `ice_parser_rt_execute()` is the main parse loop and result producer.
- Runtime state uses `struct ice_parser_rt`, `struct ice_gpr_pu` for pending updates, `struct ice_pg_cam_key`, `struct ice_pg_cam_action`, marker bytes, protocol-presence flags, and protocol offsets.
- Internal helpers build Boost TCAM keys, next-protocol keys, parse graph keys, select header-vector bits, execute ALU operations, apply pending GPR/flag/error updates, update header offset, and resolve final results.

## Control Flow

Reset clears the runtime, restores the parser pointer, loads initial TSR/header offset/program counter/root node from `mi_table[0]`, and applies initial parser flags. Packet setup copies up to `ICE_PARSER_MAX_PKT_LEN` bytes, stores the original packet length, and updates the header-vector GPRs from the current header offset.

`ice_parser_rt_execute()` loops until a terminal action, error, parse graph miss, or header offset beyond packet length. Each round loads IMEM by current program counter, generates a Boost TCAM key from TSR/priority and packet bytes, and optionally matches Boost TCAM. Without Boost, it uses IMEM key builders and ALUs. With Boost, it may take parse graph priority/key builder and individual ALUs from Boost depending on IMEM Boost-main bits.

After keys and ALUs are selected, the runtime searches exact parse graph CAM tables, then no-match CAM tables. The selected action and ALUs are executed according to parse graph priority. Updates are staged in `rt->pu` so GPR, flag, and error changes are applied together. Header offset is adjusted after pending updates if the action requests an increment/decrement.

Each successful round updates markers and protocol offsets from the action, including group expansion through marker/protocol group tables. Final result resolution copies parser flags, redirects them to packet flags, builds SW/FD/RSS key-builder flags, resolves protocol-offset pairs, and resolves PTYPE by matching marker bytes against the PTYPE marker TCAM.

## Dependencies

- Includes `ice_common.h`.
- Depends on parser structs and constants from `ice_parser.h`.
- Calls table lookup and flag helpers implemented in `ice_parser.c`: `ice_bst_tcam_match()`, `ice_pg_cam_match()`, `ice_pg_nm_cam_match()`, `ice_ptype_mk_tcam_match()`, `ice_flg_redirect()`, and `ice_xlt_kb_flag_get()`.
- Uses Linux bit helpers such as `bitrev16`, `bitrev32`, `bitrev8x4`, `BIT`, `BIT_ULL`, `memcpy`, `memset`, and `min`.

## Integration Points

- `ice_parser_run()` in `ice_parser.c` is the public entry point that prepares and invokes this runtime.
- Parser tables loaded from DDP/package sections supply all runtime IMEM, Boost, parse graph, marker, protocol, flag redirect, and XLT decisions.
- Output feeds parser result dumps and profile generation.
- Debug messages use `ICE_DBG_PARSER`, providing detailed traces of keys, actions, register updates, markers, protocols, and stop reasons.

## Risks

- The runtime implements only a subset of ALU opcodes; unsupported instructions only log and do not fail the parse round directly.
- `ice_err_add()` appears to update `pu->flg_val` instead of `pu->err_val`, which risks incorrect deferred error-bit application.
- Header-vector and register bit-selection helpers use raw copies and bit reversal; off-by-one or endian mistakes can alter parser decisions.
- `ice_parser_rt_pktbuf_set()` stores the original `pkt_len` even when copying only the capped length, so later header-offset checks compare against the original length while packet data beyond the cap is zero/unavailable.
- `ice_proto_off_resolve()` can append protocol-offset pairs without an explicit check against `ICE_PARSER_PROTO_OFF_PAIR_SIZE`, relying on protocol table behavior and loop limits.
- Runtime state is embedded in the parser object, so concurrent packet parsing on one parser instance needs external locking.

## Test/Build Signals

- Build coverage should catch missing ALU opcode constants and table helper prototypes.
- Packet parser tests should compare expected PTYPE, markers, flags, and protocol offsets across ordinary, tunneled, VLAN, and short/truncated packets.
- Negative tests should cover unsupported next-protocol key opcodes, parse graph misses, no-match CAM fallback, header offset beyond packet length, and unsupported ALU opcodes.
- Focused tests should verify deferred error updates because of the suspicious `ice_err_add()` value path.
