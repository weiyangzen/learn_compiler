# Research: sources/linux/drivers/gpu/drm/xe/xe_rtp.c

## Purpose
Implements Register Table Processing (RTP), the rule/action engine used to select platform-specific register programming entries and active workaround markers.

## Important APIs/Data Structures
- `xe_rtp_process_to_sr()` evaluates `xe_rtp_entry_sr` tables and adds matching actions to an `xe_reg_sr` table.
- `xe_rtp_process()` evaluates rule-only entries and marks active entries.
- `xe_rtp_process_ctx_enable_active_tracking()` enables bitmap tracking.
- Match helpers include `xe_rtp_match_even_instance()`, `xe_rtp_match_first_render_or_compute()`, `xe_rtp_match_not_sriov_vf()`, `xe_rtp_match_psmi_enabled()`, `xe_rtp_match_gt_has_discontiguous_dss_groups()`, and `xe_rtp_match_has_flat_ccs()`.

## Control Flow
`rule_matches()` evaluates AND groups with optional `OR` separators across platform, subplatform, stepping, graphics/media versions, integrated/discrete status, engine class, and callback predicates. For save/restore tables, matching actions are adjusted by engine MMIO base when requested and inserted into `xe_reg_sr`. VF devices skip most tables unless `process_in_vf` is true.

## Dependencies
Depends on RTP types/macros, register save/restore, configfs PSMI, GT topology, SR-IOV mode helpers, and Xe platform/GT metadata.

## Integration Points
Used by workaround tables, register whitelist processing, GT/engine register programming, and KUnit-visible tests of rule processing.

## Risks
The macro-generated tables depend on correct rule counts and action counts. Incorrect GT/media filtering can apply graphics rules to media GTs or skip needed rules. SR-IOV VF skipping must be chosen carefully for LRC versus MMIO tables.

## Test/Build Signals
KUnit-visible exports support focused RTP tests. Build validates macro expansion and table typing; runtime validation is active workaround bitmaps and register save/restore output.
