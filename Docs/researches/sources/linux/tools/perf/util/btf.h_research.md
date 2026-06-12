# Research: sources/linux/tools/perf/util/btf.h

## Purpose
Declares perf's BTF member lookup helper.

## Important APIs/data structures
- Forward declarations for `struct btf` and `struct btf_member`.
- Prototype for `__btf_type__find_member_by_name()`.

## Control flow
No executable flow.

## Dependencies
Requires callers to include libbpf BTF definitions when they need concrete member fields.

## Integration points
Included by code that performs BTF introspection.

## Risks
The double-underscore helper name signals low-level use; callers remain responsible for type validation.

## Test/build signals
Compilation of users that include only this header should not require full BTF type definitions unless dereferencing returned members.
