# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/rvu_npc_hash.h

## Purpose

`rvu_npc_hash.h` declares NPC hash-extraction and exact-match interfaces and defines the software structures used to track hash-capable MKEX fields and exact-match MAC table entries. It is the shared contract between NPC core initialization, flow steering, exact-match management, and CGX MAC address operations.

## Important APIs and Data Structures

- Secret key constants: `RVU_NPC_HASH_SECRET_KEY0`, `RVU_NPC_HASH_SECRET_KEY1`, and `RVU_NPC_HASH_SECRET_KEY2` are used for NPC field hash and exact-match Toeplitz hashing.
- Hash limits: `NPC_MAX_HASH` and `NPC_MAX_HASH_MASK` define two hash extractors with two masks each.
- Register config macros: `KEX_LD_CFG_USE_HASH()`, `KEX_LD_CFG_HASH()`, `SET_KEX_LD_HASH()`, `SET_KEX_LD_HASH_MASK()`, `GET_KEX_LD_HASH_CTRL()`, `GET_KEX_LD_HASH_MASK()`, and `SET_KEX_LD_HASH_CTRL()` encode and access hash extraction registers.
- `struct npc_mcam_kex_hash` tracks which interface/layer/ltype/ldata extractors use hash mode plus per-interface hash config, masks, and result controls.
- `npc_mkex_hash_default` provides default IPv6 hash extraction config and all-ones masks/result controls for RX and TX.
- Exact-match constants and structures include `NPC_MCAM_DROP_RULE_MAX`, `NPC_MCAM_SDP_DROP_RULE_IDX`, `enum npc_exact_opc_type`, `struct npc_exact_table_entry`, and `struct npc_exact_table`.
- Public functions cover hash update/programming/info calculation and exact-match init, feature gating, MAC add/delete/update/set/reset, promisc mode, reset by pcifunc, and drop-rule-to-pcifunc lookup.

## Control Flow

The header does not execute code, but the declared flow is: NPC init programs secrets and MKEX hash configuration, flow steering asks `npc_update_field_hash()` to convert eligible IPv6 fields into hash values, and CGX/NIX MAC address paths use the exact-match APIs when the hardware capability is enabled.

For exact match, callers first use `rvu_npc_exact_init()` and `rvu_npc_exact_has_match_table()`. MAC operations then allocate/update/delete `struct npc_exact_table_entry` records in either `NPC_EXACT_OPC_MEM` or `NPC_EXACT_OPC_CAM` storage, while `struct npc_exact_table` tracks bitmaps, per-drop-rule counters, promisc state, and linked lists.

## Dependencies

The header depends on NPC constants such as `NPC_MAX_INTF`, `NPC_MAX_LID`, `NPC_MAX_LT`, `NPC_MAX_LD`, `NIX_INTF_RX`, `NIX_INTF_TX`, and layer/ltype values from included NPC/RVU headers. It assumes kernel bit macros, list heads, mutexes, Ethernet length constants, and mailbox/CGX request structs are available through include order.

## Integration Points

- `rvu_npc.c` uses `npc_config_secret_key()` and `npc_program_mkex_hash()` during init and stores `npc_mkex_hash_default` in the default KPU profile.
- `rvu_npc_fs.c` uses `npc_update_field_hash()` and exact-match feature checks for drop-rule installation.
- `rvu_npc_hash.c` implements all declared APIs and owns the exact table behavior.
- CGX MAC mailbox handling code outside this subset can use the exact-match public functions to back MAC filter commands.

## Risks

- `npc_mkex_hash_default` is a static data definition in a header. It is marked `__maybe_unused`, but including it in many compilation units can still increase object-local data and should remain intentional.
- The header exposes hardware register access macros that require local variables named `rvu` and `blkaddr`, making misuse easy outside the expected implementation style.
- `rvu_npc_exact_reset()` is declared twice, which is harmless for identical prototypes but is a maintenance smell.
- Exact table arrays are bounded by `NPC_MCAM_DROP_RULE_MAX` and `NPC_EXACT_TBL_MAX_WAYS`; callers must keep hardware-reported counts within these software assumptions.

## Test and Build Signals

- Header compile failures will typically involve missing NPC constants, mailbox structs, or list/mutex definitions from include order.
- Static analysis should flag the duplicate prototype and any macro use without expected local variables.
- Runtime tests should validate that the default hash profile matches the programmed hardware registers and that exact-match table capacity calculations fit the declared array limits.
