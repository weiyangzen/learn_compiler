# Research: sources/linux/security/selinux/ss/mls.h

## Purpose

This header declares SELinux MLS operations and provides the MLS range hash helper. It is the policy-server API for MLS string conversion, validation, range computation, user range setup, policy conversion, and NetLabel conversion.

## Important APIs/Data Structures

- Declarations cover context string length/render/parse, level/range/context validation, range set, policy conversion, SID range computation, and user range setup.
- NetLabel declarations are real when `CONFIG_NETLABEL` is enabled and stubs otherwise.
- `mls_range_hash()` hashes low/high sensitivities and category bitmaps.

## Control Flow

Callers typically validate/parse MLS fields during context-to-SID conversion, render them during SID-to-context conversion, and compute new object/process ranges during transition decisions. NetLabel callers use export/import helpers only when packet labeling requires MLS data.

## Dependencies

The header includes `context.h`, `ebitmap.h`, and `policydb.h`, and uses `jhash` for inline hashing. It refers to `netlbl_lsm_secattr` for NetLabel integration.

## Integration Points

It is included by context hashing, security services, policydb conversion, and NetLabel glue. The hash helper contributes to `context_compute_hash()`.

## Risks

The non-NetLabel stubs for category import/export return `-ENOMEM`, which can look like allocation failure rather than feature absence. Include relationships with `context.h` are tight because contexts embed MLS ranges and MLS APIs operate on contexts.

## Test/Build Signals

Build coverage should include NetLabel on/off and MLS enabled/disabled policy configurations. Runtime tests should verify hash changes when MLS range changes and no-op behavior when MLS is disabled.
