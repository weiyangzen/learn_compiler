# Research: sources/linux/include/uapi/linux/lsm.h

## Purpose
This header defines common Linux Security Module userspace API identifiers and the extensible `lsm_ctx` context record format.

## Important APIs/data structures
- `struct lsm_ctx` contains LSM ID, LSM-specific flags, total record length, context length, and a flexible context byte array counted by `ctx_len`.
- `LSM_ID_*` constants assign stable numeric IDs for capability, SELinux, Smack, TOMOYO, AppArmor, Yama, LoadPin, SafeSetID, Lockdown, BPF, Landlock, IMA, EVM, and IPE.
- `LSM_ATTR_*` constants identify current, exec, fscreate, keycreate, previous, and socket-create attributes.
- `LSM_FLAG_SINGLE` requests special single-result handling in supported APIs.

## Control flow
Userspace receives or supplies one or more `lsm_ctx` records to LSM-aware syscalls or proc/security APIs. Each record is parsed by length first, then by LSM ID and attribute semantics known to the specific module.

## Dependencies
The header depends on `linux/stddef.h`, `linux/types.h`, and `linux/unistd.h`.

## Integration points
It integrates with LSM syscall UAPIs, security label tooling, container runtimes, audit/inspection tools, and module-specific label formats such as SELinux or AppArmor contexts.

## Risks
The flexible byte context can be string or binary data, so consumers must honor `ctx_len` and not assume NUL termination unless provided. `len` must include padding and data, making record iteration length-sensitive. ID and attribute numeric ranges reserve low values and must not be reused.

## Test/build signals
Signals include struct layout checks, multi-record parsing tests, module-specific context round trips, string and binary context tests, and LSM syscall tests for `LSM_FLAG_SINGLE`.
