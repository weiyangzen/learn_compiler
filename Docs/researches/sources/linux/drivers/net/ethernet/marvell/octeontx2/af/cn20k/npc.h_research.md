# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/cn20k/npc.h

## Purpose
This header defines CN20K NPC constants, parser nibble masks, MCAM subbank state, custom KPU/MKEX profile payload structures, and public CN20K NPC function prototypes. It is the main contract between CN20K NPC implementation code and the rest of the RVU AF driver.

## Important APIs and Data Structures
- Parse-nibble constants such as `NPC_CN20K_PARSE_NIBBLE_*`, `NPC_CN20K_PARSE_NIBBLE_INTF_RX`, and `NPC_CN20K_PARSE_NIBBLE_INTF_TX` describe which parser fields are extracted into MCAM keys.
- Register helper macros `CN20K_GET_KEX_CFG()`, `CN20K_GET_EXTR_LID()`, `CN20K_SET_EXTR_LT()`, and `CN20K_GET_EXTR_LT()` wrap CN20K NPC register access.
- `enum npc_subbank_flag` models uninitialized/free/used subbank state.
- `enum npc_dft_rule_id` enumerates default promisc, multicast, broadcast, and unicast rule slots.
- `struct npc_subbank` stores per-subbank bank ranges, bitmaps, lock, free count, and key type.
- `struct npc_priv_t` stores global NPC geometry and allocator maps, including used/free subbanks, PF-to-index maps, default-rule maps, virtual-index maps, and defrag list state.
- `struct npc_kpm_action0`, `struct npc_mcam_kex_extr`, and `struct npc_cn20k_kpu_profile_fwdata` define hardware-programming and firmware-profile payload layouts.
- Public prototypes include parser/MKEX loading, custom KPU application, MCAM entry config/read/copy/clear, index allocation/free, defrag, default-rule operations, and virtual/physical index conversion.

## Control Flow
The header does not implement flow, but it shapes the CN20K NPC lifecycle. Initialization code populates `struct npc_priv_t` and `struct npc_subbank` arrays, parser profile code consumes `struct npc_mcam_kex_extr` and `struct npc_cn20k_kpu_profile_fwdata`, MCAM code consumes `struct cn20k_mcam_entry` from `mbox.h`, and mailbox handlers use the exported prototypes to service CN20K requests.

## Dependencies
The header assumes Linux bit helpers such as `BIT_ULL()`, `GENMASK_ULL()`, `DECLARE_BITMAP()`, mutexes, lists, and fixed-width integer types are available through included driver/kernel headers. It references `struct rvu`, `struct npc_kpu_profile_adapter`, `struct npc_lt_def_cfg`, `struct npc_kpu_fwdata`, `struct cn20k_mcam_entry`, and constants such as `NPC_MAX_INTF`, `NPC_MAX_LT`, `MKEX_NAME_LEN`, and MCAM key types defined in nearby RVU/NPC/mailbox headers.

## Integration Points
`cn20k/npc.c` is the primary implementation consumer. Other RVU AF code can call `npc_priv_get()`, `npc_cn20k_init()`, `npc_cn20k_deinit()`, `npc_cn20k_ref_idx_alloc()`, `npc_cn20k_idx_free()`, default-rule helpers, and MCAM accessors. `mbox.h` provides request/response structs that match many of the prototypes here.

## Risks
- The header defines `CN20K_SET_EXTR_LT` twice with identical bodies; that is harmless at preprocessing time only if the definitions remain identical, but it is a maintainability smell.
- Several packed/profile structures encode hardware or firmware ABI; field reordering or size changes can break firmware/profile parsing.
- `struct npc_priv_t` exposes many mutable maps and locks through a global accessor, so callers must respect locking rules established in the implementation.
- Bitmap sizes and subbank limits depend on `MAX_SUBBANK_DEPTH`; changes to hardware geometry must stay within those limits.

## Test/Build Signals
Compile-time checks come from successful inclusion by `cn20k/npc.c` and other RVU AF files. Runtime signals are indirect: correct parser profile programming, custom KPU loading, X2/X4 allocation behavior, and default-rule queries all depend on these definitions matching hardware and mailbox contracts.
