# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_gen4_vf_mig.c

## Purpose
This file implements generation-4 VF migration save/load support. It manages migration state buffers, suspends/resumes VF ring activity, serializes setup/config/runtime state into the migration-state manager, validates incoming remote state, and restores PF-side VF state.

## Important APIs/Data Structures
- Lifecycle hooks: `adf_gen4_vfmig_init_device()`, `cleanup_device()`, `reset_device()`, `open_device()`, `close_device()`, `suspend_device()`, `resume_device()`.
- Validation helpers: `adf_mstate_sla_check()`, `adf_mstate_compatver_check()`, `adf_mstate_capmask_superset()`, `adf_mstate_capmask_equal()`, `adf_mstate_set_vreg()`.
- Save/load sections: `adf_gen4_vfmig_save_config/generic/misc/etr()` and matching load functions.
- State helpers: `struct adf_vf_bank_info`, `struct mig_user_sla`.
- Top-level migration APIs: `adf_gen4_vfmig_save_state()`, `load_state()`, `save_setup()`, `load_setup()`, and `adf_gen4_init_vf_mig_ops()`.

## Control Flow
Initialization allocates a 4 KiB migration state buffer and per-open `adf_gen4_vfmig` private state with an `adf_mstate_mgr`. Suspend drains each bank belonging to the VF and quiesces coalesced timers; resume clears any outstanding drain state. Save path first saves a setup preamble/config section if needed, then initializes the migration-state manager over the remaining state buffer, adds a preamble, serializes generic state (`init`, compat version, SLAs), misc PMISC mailbox/interrupt registers, and per-bank ETR state, and finally updates the preamble. Load path first ensures the remote setup section is fully present and valid, validates config compatibility (capability superset/equality and ext-DC capability), then parses the remote runtime state and restores generic VF fields, PMISC misc registers, and per-bank ETR state. Validation callbacks reject incompatible compat versions, SLA mismatches, and insufficient capability masks.

## Dependencies
The file depends on bank state save/restore hooks exposed through `adf_hw_device_data`, PF/VF state stored in `accel_dev->pf.vf_info[]`, migration-state manager helpers from `adf_mstate_mgr.h`, gen4 PF/VF register offsets, and ring drain/quiesce helpers from `adf_gen4_hw_data.c`.

## Integration Points
The exported `qat_migdev_ops` initializer is the main integration point for migration orchestration code. The file also coordinates with PF/VF mailbox state through `pfvf_mig_lock`, with rate-limiting state through SLA extraction, and with generic bank-state save/restore callbacks supplied by the hardware description.

## Risks
Migration correctness depends on many contracts holding simultaneously: section IDs, state size accounting, compat-version interpretation, capability superset/equality rules, SLA matching, and bank-state save/restore callbacks. Suspend can fail if any bank drain times out. Save/load of misc registers relies on locking around PF/VF mailbox state to avoid concurrent modification. A too-small or malformed remote setup causes `-EAGAIN` or `-EINVAL`, so higher layers must handle partial transfer semantics.

## Test/Build Signals
The full `qat_migdev_ops` table population is the key build signal. Runtime validation includes successful suspend/resume of bank drain state, reproducible save/load of config and runtime sections, and rejection of incompatible remote VF state due to capability, compatibility-version, or SLA mismatches.
