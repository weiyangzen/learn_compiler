# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/rvu_npc_fs.h

## Purpose

`rvu_npc_fs.h` declares shared flow-steering helpers and constants used to convert packet flow fields into NPC MCAM metadata. It is the small public interface for `rvu_npc_fs.c` within the AF driver.

## Important APIs and Data Structures

- `IPV6_WORDS` defines the four 32-bit words used for IPv6 address conversion.
- `NPC_BYTESM`, `NPC_HDR_OFFSET`, `NPC_KEY_OFFSET`, and `NPC_LDATA_EN` describe legacy KEX LDATA config bitfields.
- `npc_update_entry()` writes one logical field value/mask into an MCAM metadata keyword array.
- `npc_update_flow()` writes a whole requested flow into MCAM metadata and records the normalized packet/mask in a rule object.
- `npc_populate_mcam_mdata()` binds a common `struct mcam_entry_mdata` view to either legacy or CN20K MCAM entry storage.

The header references `enum key_fields`, `struct rvu`, `struct mcam_entry_mdata`, `struct flow_msg`, `struct rvu_npc_mcam_rule`, `struct cn20k_mcam_entry`, and `struct mcam_entry` from surrounding NPC/RVU headers.

## Control Flow

This header contains declarations only. Its APIs are used after flow steering initialization has scanned the active MKEX profile. Callers populate `mcam_entry_mdata`, call `npc_update_entry()` or `npc_update_flow()`, then pass the resulting entry to the MCAM write path.

## Dependencies

The constants rely on Linux `GENMASK_ULL()` and `BIT_ULL()` macros being available through prior includes. The function declarations depend on AF driver-internal type definitions and are not standalone.

## Integration Points

- `rvu_npc_fs.c` implements all declared functions.
- `rvu_npc_hash.c` calls `npc_update_entry()` while replacing full IPv6 addresses with 32-bit hash results.
- CN20K and legacy MCAM write paths share `npc_populate_mcam_mdata()` to avoid duplicating field-to-keyword logic.

## Risks

- The legacy LDATA bitfield constants are not valid for every CN20K extraction format; CN20K-specific code uses separate macros where required.
- The header does not document that `npc_update_entry()` depends on precomputed `mcam->rx_key_fields` or `tx_key_fields`; calling it before `npc_flow_steering_init()` would produce empty or wrong entries.
- Type availability depends on include order.

## Test and Build Signals

- Include-order build failures are the main header-level signal.
- Runtime signals for these declarations show up through flow install tests: missing fields leave MCAM keyword masks empty, while wrong bitfield constants lead to unsupported feature reporting or malformed entries.
