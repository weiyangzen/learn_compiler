# Research: sources/linux/drivers/crypto/marvell/octeontx/otx_cptpf_ucode.c

## Purpose
Implements OcteonTX CPT PF microcode loading and engine-group management. It parses firmware tar archives, loads microcode images into DMA memory, reserves AE/SE engines into groups, programs per-core microcode base registers, exposes sysfs controls, and constructs default engine groups for kernel crypto use.

## Important APIs/Data Structures
- Tar parsing uses `struct tar_arch_info_t`, `struct tar_blk_t`, and `struct tar_ucode_info_t`.
- Engine-group state is manipulated through `struct otx_cpt_eng_grps`, `struct otx_cpt_eng_grp_info`, and `struct otx_cpt_engs_rsvd` from `otx_cptpf_ucode.h`.
- Key exported entry points are `otx_cpt_try_create_default_eng_grps()`, `otx_cpt_set_eng_grps_is_rdonly()`, `otx_cpt_disable_all_cores()`, `otx_cpt_cleanup_eng_grps()`, `otx_cpt_init_eng_grps()`, and `otx_cpt_uc_supports_eng_type()`.
- Important internal lifecycle functions include `load_tar_archive()`, `ucode_load()`, `create_engine_group()`, `delete_engine_group()`, `reserve_engines()`, `eng_grp_update_masks()`, `enable_eng_grp()`, and `disable_eng_grp()`.

## Control Flow
- Initialization allocates per-group bitmaps, determines supported engine types from PF type, and creates the writable `ucode_load` sysfs control.
- `ucode_load_store()` parses user input either as engine-group creation requests with engine counts plus firmware names, or as deletion requests for an existing group.
- Group creation loads microcode from a raw firmware file or tar archive, optionally detects mirrorable existing groups, reserves available engines, computes engine bitmaps, creates a read-only info sysfs file, and enables the group by programming per-core microcode base plus group/core enable registers.
- Group deletion removes mirroring, disables hardware use of the group, unloads microcode, releases reserved engines, and removes the info sysfs file.
- Default-group creation is attempted once when VFs are first enabled; it scans the bundled tar archive for matching SE/AE microcode and creates whole-device groups for kernel crypto use.

## Dependencies
- Uses firmware loading APIs, DMA-coherent allocation, bitmap utilities, sysfs file creation, PCI device access, and PF register programming.
- Relies on `otx_cptpf.h` for PF device access and `otx_cpt_hw_types.h` for engine/group registers and limits.

## Integration Points
- Drives the engine-group state that PF mailbox code later uses to bind VFs to queue groups.
- Provides the firmware and hardware setup needed before VF-side crypto algorithms can function.
- Exposes a sysfs management interface for userspace engine-group reconfiguration.

## Risks
- The parser for `ucode_load` is compact but strict; maintenance changes can easily introduce ambiguous or rejected configuration strings.
- Mirroring and engine-sharing logic modifies requested engine counts in place and depends on correct reference counting, making it fragile under future extension.
- Hardware disablement waits on busy bits with bounded retries; hung engines could block cleanup or reconfiguration.
- Firmware validation is mostly structural and type-based; malformed but structurally valid images could still fail later in hardware.

## Test/Build Signals
- Build signal: this is PF-only infrastructure linked into `octeontx-cpt`.
- Runtime signals include successful `ucode_load` sysfs creation, successful default-group creation when SR-IOV is enabled, correct group info files, and stable delete/recreate cycles.
- Important tests cover tar archive parsing, single-ucode SE/AE scenarios, mirrored group reuse, invalid configuration strings, and cleanup after partial failures.
