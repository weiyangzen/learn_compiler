# Research: sources/linux/drivers/crypto/marvell/octeontx/otx_cptpf_ucode.h

## Purpose
Defines the PF-side data model for OcteonTX CPT microcode objects, engine reservations, engine groups, mirroring metadata, and the exported engine-group management APIs.

## Important APIs/Data Structures
- `enum otx_cpt_ucode_type` labels AE and SE microcode families.
- `struct otx_cpt_ucode_hdr` describes the on-disk firmware header consumed by the loader.
- `struct otx_cpt_ucode` stores loaded firmware metadata plus DMA and virtual addresses.
- `struct otx_cpt_engs_rsvd`, `struct otx_cpt_mirror_info`, `struct otx_cpt_eng_grp_info`, and `struct otx_cpt_eng_grps` model reservations, sharing, and global group state.
- Exported APIs are `otx_cpt_init_eng_grps()`, `otx_cpt_cleanup_eng_grps()`, `otx_cpt_try_create_default_eng_grps()`, `otx_cpt_set_eng_grps_is_rdonly()`, and `otx_cpt_uc_supports_eng_type()`.

## Control Flow
- This header is declarative, but its structures define the state transitions implemented in `otx_cptpf_ucode.c`.
- Fields like `is_enabled`, `mirror`, `eng_ref_cnt`, and `is_rdonly` are the state variables that gate group creation, VF-driven immutability, and cleanup behavior.

## Dependencies
- Depends on PCI, module, type, and hardware-layout headers.
- Is consumed by PF main, PF mailbox, and PF microcode sources.

## Integration Points
- Serves as the shared schema for all PF microcode and engine-group code.
- Embeds directly into `struct otx_cpt_device`, making it the long-lived PF configuration state.

## Risks
- The header encodes OcteonTX 83xx assumptions such as `OTX_CPT_MAX_ETYPES_PER_GRP == 1`, so reuse across broader hardware families would require care.
- Several fields are lifecycle-sensitive pointers into DMA memory and sysfs attributes; mismatched ownership handling in C files would lead to leaks or invalid accesses.

## Test/Build Signals
- Build signal: structure field changes would force coordinated updates in multiple PF-side source files.
- Runtime signals come from successful engine-group creation, info reporting, and cleanup using this state model.
