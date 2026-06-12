# Research: sources/linux/drivers/crypto/marvell/octeontx2/otx2_cptpf_ucode.h

## Purpose
This header declares the PF microcode and engine-group model. It defines firmware metadata, available/reserved engine accounting, group mirroring state, and the public APIs for engine-group initialization, creation, capability discovery, teardown, and devlink customization.

## Important APIs/data structures
- Microcode typing enums: `enum otx2_cpt_ucode_type`.
- Firmware metadata: `struct otx2_cpt_ucode_ver_num`, `struct otx2_cpt_ucode_hdr`, `struct otx2_cpt_ucode`, `struct otx2_cpt_uc_info_t`.
- Engine accounting: `struct otx2_cpt_engs_available`, `struct otx2_cpt_engs_rsvd`, `struct otx2_cpt_engines`.
- Group state: `struct otx2_cpt_mirror_info`, `struct otx2_cpt_eng_grp_info`, `struct otx2_cpt_eng_grps`.
- Public APIs:
  - `otx2_cpt_init_eng_grps()`
  - `otx2_cpt_cleanup_eng_grps()`
  - `otx2_cpt_create_eng_grps()`
  - `otx2_cpt_disable_all_cores()`
  - `otx2_cpt_get_eng_grp()`
  - `otx2_cpt_discover_eng_capabilities()`
  - `otx2_cpt_dl_custom_egrp_create()`
  - `otx2_cpt_dl_custom_egrp_delete()`
  - `find_engines_by_type()`

## Control flow
This header provides no executable control flow, but it defines the state machine used by the `.c` implementation:
- firmware is loaded into `struct otx2_cpt_ucode`,
- engines are reserved in `struct otx2_cpt_engs_rsvd`,
- each group records whether it is enabled and whether it mirrors another group,
- the top-level `struct otx2_cpt_eng_grps` lock serializes all mutations.

## Dependencies
- Includes PCI, types, module support, `otx2_cpt_hw_types.h`, and `otx2_cpt_common.h`.
- Forward-declares `struct otx2_cptpf_dev` so the PF object can be referenced without including PF main definitions.

## Integration points
- `otx2_cptpf_main.c` owns one `struct otx2_cpt_eng_grps` inside `struct otx2_cptpf_dev`.
- `otx2_cptpf_mbox.c` queries engine-group numbers through `otx2_cpt_get_eng_grp()`.
- Devlink hooks use the custom create/delete APIs.

## Risks
- `OTX2_CPT_MAX_ETYPES_PER_GRP` hard-limits groups to two engine types, which matches the SE+IE design but constrains future combinations.
- Engine counts and reference arrays assume `OTX2_CPT_MAX_ENGINES` upper bounds; callers must validate actual hardware counts.
- Mirroring state is subtle because `mirror.is_ena`, `mirror.idx`, and `ref_count` encode two directions of relationship.

## Test/build signals
- Build signal: this header is required by PF main, PF mailbox, and PF microcode implementation.
- Runtime signal: coherent engine counts, mirror state, and devlink operations all depend on this data model matching the implementation.
