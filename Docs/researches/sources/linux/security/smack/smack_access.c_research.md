# Research: sources/linux/security/smack/smack_access.c

## Purpose

`smack_access.c` implements Smack label definitions, rule lookup, access enforcement, auditing, label import/lookup, NetLabel security attribute population, secid translation, and capability override checks.

## Important APIs/Data Structures

- Built-in labels: `smack_known_huh`, `smack_known_hat`, `smack_known_star`, `smack_known_floor`, and `smack_known_web`.
- Global stores: `smack_known_list`, `smack_known_hash`, `smack_known_lock`, `smack_onlycap_list`, `smack_onlycap_lock`, and `smack_next_secid`.
- Access APIs: `smk_access_entry()`, `smk_access()`, `smk_tskacc()`, `smk_curacc()`, and `smack_str_from_perm()`.
- Audit APIs: `smack_log()` and `smack_log_callback()` when `CONFIG_AUDIT` is enabled.
- Label APIs: `smk_insert_entry()`, `smk_find_entry()`, `smk_parse_label_len()`, `smk_parse_smack()`, `smk_import_entry()`, `smk_import_valid_label()`, and `smack_from_secid()`.
- Network/capability APIs: `smk_netlbl_mls()`, `smack_populate_secattr()`, `smack_privileged_cred()`, and `smack_privileged()`.

## Control Flow

`smk_access()` handles hardcoded Smack label semantics first: star subject denies, web object/subject allows, star object allows, equal labels allow, floor/hat read-like access allows. Otherwise it searches the subject label's rule list under RCU and requires the requested bits to be contained in the rule, with write implying lock. Bring-up and unconfined modes can return positive marker values under the relevant configuration.

`smk_tskacc()` evaluates global label rules, applies task-local rules as a further restriction when present, and allows `CAP_MAC_OVERRIDE` through `smack_privileged()`. Audit logging converts permission bits to `rwxatlb` strings and delegates to common LSM audit when policy says to log.

Label import parses a valid label prefix, locks the known-label table, reuses an existing canonical entry or allocates a new `smack_known`, assigns a secid, populates NetLabel attributes, initializes rule state, and publishes the entry to RCU list/hash structures.

## Dependencies

The file depends on Smack declarations, Linux allocation, filesystem and scheduler headers, RCU list/hash traversal, capability checks through `cap_capable()`, NetLabel category maps, audit infrastructure, and Kconfig symbols for audit and bring-up.

## Integration Points

`smack_lsm.c` uses access helpers for LSM hook enforcement and label imports for xattrs, credentials, sockets, and IPC. `smackfs.c` manages rules and known labels through the shared lists and locks. Network code uses `smack_populate_secattr()` and `smack_from_secid()` to interoperate with NetLabel and secids.

## Risks

Rule lookup compares canonical label string pointers, so labels must be imported through the shared table before use. Access semantics for special labels are hardcoded and security-sensitive. Label parsing rejects leading options and unsafe characters; relaxing it can break Smack filesystem command parsing. Secid allocation is monotonic and labels are never deleted, so long-running systems rely on bounded label creation. Onlycap checks must hold RCU while scanning the privilege label list.

## Test/Build Signals

Runtime signals include correct special-label access results, explicit rule allow/deny behavior, task-local restriction behavior, CAP_MAC_OVERRIDE only for eligible labels, expected audit records, successful label import deduplication, NetLabel secattr creation for short and long labels, and secid-to-label translation returning `?` for unknown secids.
