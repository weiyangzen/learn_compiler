# Research: sources/linux/drivers/crypto/marvell/octeontx2/otx2_cptpf_ucode.c

## Purpose
This file manages CPT microcode and engine groups on the PF. It loads firmware images, classifies them by engine type, allocates DMA storage, reserves cores, enables/disables engine groups, supports microcode mirroring between groups, performs temporary capability-discovery setup, exposes devlink-driven custom engine-group creation/deletion, and applies several CN10K-specific control/errata sequences.

## Important APIs/data structures
- Firmware bookkeeping: `struct fw_info_t`, `struct otx2_cpt_uc_info_t`, `load_fw()`, `cpt_ucode_load_fw()`, `cpt_ucode_release_fw()`, `get_ucode()`.
- Engine bookkeeping: `find_engines_by_type()`, `reserve_engines()`, `release_engines()`, `eng_grp_update_masks()`, `update_ucode_ptrs()`.
- Group lifecycle: `create_engine_group()`, `delete_engine_group()`, `delete_engine_grps()`, `enable_eng_grp()`, `disable_eng_grp()`.
- Core programming: `cpt_set_ucode_base()`, `cpt_attach_and_enable_cores()`, `cpt_detach_and_disable_cores()`, `otx2_cpt_disable_all_cores()`.
- Public PF APIs: `otx2_cpt_init_eng_grps()`, `otx2_cpt_cleanup_eng_grps()`, `otx2_cpt_create_eng_grps()`, `otx2_cpt_get_eng_grp()`, `otx2_cpt_discover_eng_capabilities()`, `otx2_cpt_dl_custom_egrp_create()`, `otx2_cpt_dl_custom_egrp_delete()`.
- Capability discovery flow uses `LOAD_FVC` opcodes and the shared request/LF infrastructure.

## Control flow
- Initialization starts with `otx2_cpt_init_eng_grps()`, which seeds counts, validates total engine count, and allocates per-group bitmaps.
- `otx2_cpt_create_eng_grps()` loads firmware for SE, IE, and AE, then creates default groups in order:
  - SE-only for symmetric crypto,
  - SE+IE for IPsec, sharing SE engines via mirroring when possible,
  - AE-only for asymmetric crypto.
- Group creation loads/copies microcode into DMA memory, optionally detects a compatible already-enabled group to mirror, reserves engine counts, computes engine bitmaps, writes UCODE base registers, attaches/enables cores, and marks the group enabled.
- Cleanup or deletion reverses that sequence by removing mirroring, detaching/disabling cores, unloading microcode, releasing engine counts, and clearing enabled state.
- `otx2_cpt_discover_eng_capabilities()` creates small temporary groups, initializes one LF, submits `LOAD_FVC` once per engine type, polls completions, captures capability words, then tears down both the LF and temporary groups.
- Devlink customization parses a semicolon-delimited string describing engine counts and firmware names, then uses the same group-creation primitives under lock.

## Dependencies
- Depends on PF mailbox register access helpers from `otx2_cpt_mbox_common.c`.
- Reuses LF queue/instruction code from `otx2_cptlf.h` and request/instruction definitions from `otx2_cpt_reqmgr.h`.
- Uses firmware APIs, bitmap helpers, DMA APIs, and PCI accessors.
- Requires PF fields such as `has_cpt1`, `pf_id`, `afpf_mbox`, and `eng_grps`.

## Integration points
- PF probe seeds engine counts, disables all cores, and later calls `otx2_cpt_init_eng_grps()`.
- SR-IOV enable calls `otx2_cpt_discover_eng_capabilities()` and then `otx2_cpt_create_eng_grps()`.
- VF mailbox `GET_ENG_GRP_NUM` and inline-IPsec setup depend on the engine groups created here.
- Devlink customization hooks in `otx2_cpt_devlink` call the custom create/delete entry points.

## Risks
- Group creation is stateful and cross-coupled through reference counts, mirror relationships, and shared engine bitmaps; partial failure handling is complex.
- Firmware selection depends on both version-string parsing and hardware revision matching, so naming mismatches or wrong RID selection block group creation.
- Capability discovery temporarily creates engine groups and an LF before VFs exist; failures here prevent VF enablement entirely.
- Several CN10K errata workarounds are embedded here, including RNM entropy gating and AF control/diagnostic programming; removing or misordering them could cause subtle hardware faults.

## Test/build signals
- Build signal: this file exports the PF engine-group management APIs used by PF main and devlink code.
- Runtime signal: successful SR-IOV enable requires engine capability discovery and default group creation to complete.
- Observable outcomes include firmware load logs, enabled engine groups, correct VF engine-group queries, and successful custom devlink group operations.
