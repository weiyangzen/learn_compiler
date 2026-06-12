# Research: sources/linux/net/dns_resolver/dns_query.c

## Purpose
This file exports `dns_query()`, the kernel helper that performs DNS lookups by requesting a `dns_resolver` key, thereby upcalling to userspace and returning cached DNS result data to kernel callers.

## Important APIs and Data Structures
The main API is `int dns_query(struct net *net, const char *type, const char *name, size_t namelen, const char *options, char **_result, time64_t *_expiry, bool invalidate)`. It constructs a key description of the form `[type:]name`, uses `request_key_net()` with `key_type_dns_resolver`, and reads a `struct user_key_payload` from the returned key.

## Control Flow
The function validates the name and optional query type, allocates a NUL-terminated description, and normalizes absent options to an empty string. It temporarily uses `dns_resolver_cache` credentials while calling `request_key_net()` so results are looked up in the protected DNS resolver keyring. After a key is returned, it locks the key semaphore for reading, grants root invalidation/view flags, validates the key, checks for a stored DNS error, copies the result with `kmemdup_nul()` if requested, stores expiry if requested, optionally invalidates the key, and drops references.

## Dependencies
The implementation depends on the key retention service, net namespace-aware key lookup, user key payload helpers, `dns_resolver_cache` from `dns_key.c`, and public DNS resolver headers.

## Integration Points
Kernel consumers such as network filesystems call `dns_query()` to trigger userspace DNS helpers. Userspace must provide request-key rules for the `dns_resolver` key type. The returned payload and expiry are produced by `dns_key.c` key instantiation.

## Risks
Invalid names shorter than 3 bytes or longer than 255 bytes fail before upcall. Missing or misconfigured request-key helpers surface as request-key errors. Callers that request `_result` own the allocated result and must free it. `invalidate=true` forces cache invalidation after use, which may increase lookup cost. The helper assumes `dns_resolver_cache` has been initialized by module init.

## Test and Build Signals
Build signals include successful export of `dns_query`. Runtime signals include successful lookups via configured request-key helpers, expected negative DNS errors from resolver payloads, correct expiry reporting, and correct behavior in a target network namespace.
