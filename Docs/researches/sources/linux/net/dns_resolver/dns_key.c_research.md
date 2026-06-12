# Research: sources/linux/net/dns_resolver/dns_key.c

## Purpose
This file implements the `dns_resolver` key type and its private cache credentials. It validates and stores DNS lookup payloads supplied by userspace request-key helpers, supports DNS error payloads, and initializes a protected keyring used by kernel DNS queries.

## Important APIs and Data Structures
`struct key_type key_type_dns_resolver` defines the key type operations: preparse, instantiate, match, describe, read, revoke, and destroy. The payload uses two slots from `internal.h`: `dns_key_data` for a `struct user_key_payload` and `dns_key_error` for an encoded negative DNS error pointer.

`dns_resolver_cache` is a prepared credential set with a special `.dns_resolver` thread keyring. `dns_resolver_debug` is a module parameter used by debug macros. `DNS_ERRORNO_OPTION` names the `dnserror` option parsed from string payloads.

## Control Flow
`dns_resolver_preparse()` accepts either a string result or a packed server-list result. String payloads must be NUL-terminated and may include `#key=value` options after the result. The `dnserror=<n>` option stores an error and suppresses normal result caching. Server-list payloads are recognized by a leading zero byte and validated for content type and version; failed lookup statuses get a short expiry when no expiry was supplied.

Positive data is copied into a flex-allocated `user_key_payload`; `dns_resolver_free_preparse()` frees it on preparse cleanup. Matching is case-insensitive and treats a trailing dot as optional. Reading returns the stored DNS error or delegates to `user_read()`.

Module init creates kernel credentials, allocates the `.dns_resolver` keyring, registers the key type, and stores the credential pointer. Module exit revokes the keyring, unregisters the key type, and drops the credentials.

## Dependencies
The file depends on the Linux key retention service, user key payload helpers, DNS resolver public headers, and internal debug/payload definitions from `internal.h`.

## Integration Points
`dns_query.c` uses `dns_resolver_cache` and `key_type_dns_resolver` to perform protected request-key lookups. Userspace integrates through request-key instantiation data. Kernel consumers read resolver results using the exported `dns_query()` API from the sibling file.

## Risks
Payload parsing is strict: missing NUL termination, invalid option length, invalid error values, or unsupported server-list content/version return `-EINVAL`. The cache credential keyring is security-sensitive because it prevents unprivileged preinstallation of malicious DNS results. Server-list binary payload layout must stay synchronized with public DNS resolver definitions.

## Test and Build Signals
Build requires `CONFIG_KEYS` and `CONFIG_DNS_RESOLVER`. Runtime signals include successful key type registration, `.dns_resolver` keyring creation, correct request-key instantiation from DNS helpers, expected negative error returns for `dnserror`, and key description/read behavior through keyctl diagnostics.
