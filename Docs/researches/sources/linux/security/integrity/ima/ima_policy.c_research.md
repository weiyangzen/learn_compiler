# Research: sources/linux/security/integrity/ima/ima_policy.c
## Purpose
This file owns IMA policy construction, parsing, validation, matching, display, and runtime replacement. It converts boot parameters, built-in policy arrays, architecture policy strings, and securityfs-loaded custom policy lines into `struct ima_rule_entry` lists that drive measurement, appraisal, audit, hash, and key/critical-data decisions.

## Important APIs/Data Structures
- `struct ima_rule_entry` is the central rule object: action bits, match flags, hook function, mask, filesystem selectors, uid/gid/fowner/fgroup predicates, PCR, allowed hash algorithms, LSM conditions, keyring/label filters, and optional template.
- `ima_match_policy()` is the hot-path API used by IMA callers to determine action flags, PCR, template, and allowed hash algorithms.
- `ima_parse_add_rule()`, `ima_check_policy()`, `ima_update_policy()`, and `ima_delete_rules()` implement staged custom policy loading.
- `ima_policy_start()`, `ima_policy_next()`, `ima_policy_stop()`, and `ima_policy_show()` expose readable policy state when `CONFIG_IMA_READ_POLICY` is enabled.
- Built-in rule arrays include `dont_measure_rules`, `original_measurement_rules`, `default_measurement_rules`, `default_appraise_rules`, `build_appraise_rules`, `secure_boot_rules`, and `critical_data_rules`.

## Control Flow
Boot parameters set `ima_policy`, `ima_use_appraise_tcb`, `ima_use_secure_boot`, `ima_use_critical_data`, and `ima_fail_unverifiable_sigs`. `ima_init_policy()` adds selected built-in and architecture rules, initializes the setxattr algorithm gate, and computes `ima_policy_flag`. Runtime writes call `ima_parse_add_rule()` into `ima_temp_rules`; release-time validation calls `ima_update_policy()` to splice temporary rules into `ima_policy_rules`, switch the active RCU pointer, recompute flags, and process queued key measurements. Rule matching walks the active list under RCU, accumulates matching action bits, applies do/dont precedence through `actmask`, and stops when all requested action classes are resolved.

## Dependencies
This code depends on IMA internals from `ima.h`, Linux parser helpers, RCU lists, audit, LSM rule helpers, filesystem magic values, uid/gid helpers, hash algorithm tables, crypto algorithm availability, and template descriptors from `ima_template.c`. Optional behavior is controlled by IMA appraisal, asymmetric key measurement, read-policy, trusted keyring, and architecture policy configuration.

## Integration Points
Policy results feed IMA measurement/appraisal callers through `ima_match_policy()`. Custom policy loading integrates with IMA securityfs code outside this file via the staged rule APIs. LSM policy reload notifications enter through `ima_lsm_policy_change()`. Template validation uses `lookup_template_desc()` and `template_desc_init_fields()`. Successful custom policy activation calls `ima_process_queued_keys()` so asymmetric keys queued before policy load can be measured.

## Risks
The policy parser has a large compatibility surface and strict action/flag combinations; parser regressions can silently weaken or over-enforce IMA. RCU replacement and shallow-copy LSM rule updates require careful ownership rules for strings, option lists, and LSM filter pointers. `SETXATTR_CHECK` is intentionally restricted to one effective hash policy through an atomic compare-exchange, so multiple rules can produce surprising first-wins behavior. Template choices can make modsig or fs-verity evidence hard to validate if recommended fields are absent.

## Test/Build Signals
Build coverage depends on many `CONFIG_IMA_*`, `CONFIG_INTEGRITY_*`, and LSM options. Useful validation signals are successful IMA policy writes, expected audit records for invalid rules, readable policy output under `CONFIG_IMA_READ_POLICY`, custom policy activation causing queued keys to drain, and boot tests with `ima_policy=`, `ima_tcb`, `ima_appraise_tcb`, secure boot, and architecture-provided policies.
