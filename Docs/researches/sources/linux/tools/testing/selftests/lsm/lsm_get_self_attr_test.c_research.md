# Research: sources/linux/tools/testing/selftests/lsm/lsm_get_self_attr_test.c

## Purpose
This kselftest validates the `lsm_get_self_attr()` syscall for process security attributes. It checks invalid argument handling, flag validation, single-LSM selection, and consistency with `/proc/self/attr/*` for supported LSMs.

## Important APIs/Data Structures
The central data structure is `struct lsm_ctx`, which can be returned as a packed sequence; `next_ctx()` advances across entries using `sizeof(*ctxp) + ctxp->ctx_len`. The tests use `LSM_ATTR_CURRENT`, `EXEC`, `FSCREATE`, `KEYCREATE`, `PREV`, `SOCKCREATE`, `LSM_FLAG_SINGLE`, and LSM IDs from `<linux/lsm.h>`.

## Control Flow
Individual `TEST()` cases cover null size, null context probing, too-small buffers, invalid single flags, overset attr/flag combinations, and a basic attribute read. The basic test first lists active LSM IDs, computes how many should support each attr, invokes `lsm_get_self_attr()`, and compares the first returned context with the matching procfs attr where available.

## Dependencies
The test depends on the LSM syscalls, securityfs `/sys/kernel/security/lsm`, procfs attributes, kselftest harness, and a kernel with one or more LSMs enabled.

## Integration Points
It uses `common.c` helpers as an oracle and complements the list/set syscall tests. It exercises the ABI's multi-LSM packing and single-LSM lookup behavior.

## Risks
Expected counts are hard-coded to SELinux, Smack, and AppArmor behavior; new attribute-capable LSMs may require updates. Procfs attributes can be unavailable or empty depending on policy/state, so some comparisons are conditional.

## Test/Build Signals
`TEST_HARNESS_MAIN` reports per-case results. Expected errors include `EINVAL`, `E2BIG`, and `EOPNOTSUPP` depending on active LSM support. Failures usually indicate syscall ABI regression, changed LSM support matrix, or inaccessible proc/securityfs state.
