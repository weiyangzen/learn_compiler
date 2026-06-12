# Research: sources/linux/security/keys/process_keys.c

## Purpose

This file manages keyrings attached to credentials: thread, process, session, user, and user-session keyrings. It also implements special keyring ID lookup, possession detection, process keyring search ordering, session keyring join/install operations, and task-work replacement of a parent's session keyring.

## Important APIs/Data Structures

- `root_key_user` seeds the UID 0 quota/user tracking record.
- `get_user_register()` creates a namespace-local `.user_reg` keyring.
- `look_up_user_keyrings()` creates/finds `_uid.<uid>` and `_uid_ses.<uid>` keyrings.
- Install helpers create thread/process/session keyrings in credential structures.
- `search_cred_keyrings_rcu()` searches thread, process, session, or fallback user-session keyrings.
- `search_process_keyrings_rcu()` also searches requestor credentials from an assumed request-key auth token.
- `lookup_user_key()` resolves serials and `KEY_SPEC_*` IDs with optional creation and permission checks.
- `join_session_keyring()` installs anonymous or named session keyrings.

## Control Flow

User keyring lookup ensures the namespace register exists, then finds or creates the UID keyring and user-session keyring, linking user-session to user and the register. Special keyring lookup in `lookup_user_key()` may lazily install thread, process, or session keyrings, then reacquire credentials and retry. Positive serial lookup uses `key_lookup()`, then searches process keyrings to determine possession.

Search order is thread, process, explicit session, or user-session fallback. Errors are prioritized so success wins, then negative-key hits, then no-key, then access errors. Session joining prepares new credentials, creates or finds a named keyring under a mutex, installs it, and commits the credentials. `key_change_session_keyring()` applies a session keyring to a parent task at resume time after copying the parent's identity and security state into a prepared credential.

## Dependencies

The file depends on credential allocation/commit, user namespaces, keyring allocation/search/link, request-key auth payloads, key validation, permission checks, task work, and UID/GID update hooks. It uses the generic key core for references and serial lookup.

## Integration Points

`keyctl.c` calls the install/join/lookup paths for most syscalls. `request_key.c` uses process keyring search and destination selection. `proc.c` uses credential search to determine possession. Credential change hooks `key_fsuid_changed()` and `key_fsgid_changed()` keep thread keyring ownership aligned with fsuid/fsgid.

## Risks

Possession is security-sensitive because it enables possessor permission bits; search context and credential selection must be correct. Special keyring creation changes credentials mid-lookup, requiring the retry path. User/session keyring creation is serialized to avoid duplicate named rings. Request-key auth search must not expose request-key auth keys recursively. Session-to-parent replacement must preserve parent credential fields and reject unsafe parent relationships.

## Test/Build Signals

Tests should cover all `KEY_SPEC_*` IDs, lazy keyring creation, possession detection for directly linked and nested keys, session join by name and anonymous session creation, user keyring fallback, requestor keyring lookup during request-key upcalls, fsuid/fsgid ownership updates, and `KEY_SPEC_GROUP_KEYRING` returning unsupported/invalid behavior.
