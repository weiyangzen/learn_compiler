# Research: sources/linux/arch/x86/kvm/vmx/vmcs_shadow_fields.h

## Purpose
Provides the declarative field list for VMCS shadow synchronization using an X-macro pattern, separating read-only and read-write shadowed VMCS12 fields.

## Important APIs/Data Structures
- `SHADOW_FIELD_RO(x, y)` and `SHADOW_FIELD_RW(x, y)`: caller-provided macros expanded over the field list.
- The list itself enumerates 16-bit, 32-bit, natural-width, and 64-bit VMCS fields that participate in shadow syncing.

## Control Flow
- There is no executable control flow; inclusion-time macro expansion generates different artifacts depending on the including file.
- The header first ensures at least one of the shadow macros is defined, provides empty defaults for the other, expands the field list, then undefines both macros.

## Dependencies
- Depends on surrounding include context defining `SHADOW_FIELD_RO` and/or `SHADOW_FIELD_RW`.
- Field names and struct-member names must match VMCS encodings and `struct vmcs12`.

## Integration Points
- Used by nested VMX shadowing code to generate synchronized field-handling tables or statements without duplicating the canonical field list.
- The comments document an important contract: shadowed fields must be synced in `prepare_vmcs02`, not only in rare paths.

## Risks
- This is meta-programming infrastructure; accidental additions/removals change shadow semantics in non-obvious ways.
- The file intentionally excludes fields modified during emulated VMX instruction paths, so changing that assumption requires broader shadow-sync changes.

## Test/Build Signals
- Build-time errors are immediate if neither shadow macro is defined or if a field/member name goes stale.
- Runtime validation is indirect through nested VMCS shadow correctness.
