# Research: sources/linux/drivers/crypto/marvell/octeontx2/otx2_cpt_devlink.c

## Purpose
Implements the devlink management surface for the OcteonTX2/CN10K CPT PF driver. It exposes runtime parameters for engine-group creation/deletion and T106 mode control, and reports running firmware versions for AE/SE/IE engine groups.

## Important APIs/Data Structures
- Parameter handlers are `otx2_cpt_dl_egrp_create()`, `otx2_cpt_dl_egrp_delete()`, `otx2_cpt_dl_t106_mode_get()`, and `otx2_cpt_dl_t106_mode_set()`.
- `otx2_cpt_devlink_info_get()` reports running firmware versions by walking PF engine groups.
- `otx2_cpt_register_dl()` and `otx2_cpt_unregister_dl()` own devlink allocation and teardown.
- `struct otx2_cpt_devlink` carries the devlink handle and backpointer to the PF device.

## Control Flow
- Registration allocates a devlink instance, stores PF-private state in `devlink_priv()`, registers driver parameters, and then registers the devlink itself.
- Engine-group create/delete handlers delegate directly to PF-specific custom helpers using the devlink parameter context.
- T106 mode reads or writes `CPT_AF_CTL` through AF mailbox register helpers, but writes are rejected if VFs are enabled or engine groups already exist.
- Info queries publish running firmware versions for the first engine group found for each AE/SE/IE type.

## Dependencies
- Depends on the PF device definition and AF mailbox register access helpers from the wider OcteonTX2 CPT stack.
- Uses the kernel devlink API and extack-capable parameter handlers.

## Integration Points
- Connects PF engine-group and firmware state to userspace management through devlink.
- Uses engine-group scanning helpers from the PF microcode subsystem and AF mailbox access from shared common code.

## Risks
- T106 mode writes are conditioned on both VF count and engine-group creation state; if those invariants drift, userspace-visible policy changes unexpectedly.
- Info reporting stops on the first matching engine type and depends on valid `ucode->ver_str` contents inside engine-group state.

## Test/Build Signals
- Build signal: linked into the PF object only for the OcteonTX2 family.
- Runtime signals include successful devlink registration, visible driver parameters, valid firmware version reporting, and correct permission failures when trying to change T106 mode after PF/VF setup.
