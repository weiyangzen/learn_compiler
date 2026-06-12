# Research: sources/linux/arch/sparc/include/asm/tsb.h

## Purpose
SPARC64 translation-storage-buffer tag, entry, and patching helpers used by the MMU fast path.

## Important APIs/Data Structures
- Key macros/constants: `TSB_TAG_LOCK_BIT`, `TSB_TAG_LOCK_HIGH`, `TSB_TAG_INVALID_BIT`, `TSB_TAG_INVALID_HIGH`, `TSB_LOAD_QUAD`, `TSB_LOAD_TAG_HIGH`, `TSB_LOAD_TAG`, `TSB_CAS_TAG_HIGH`, and 16 more.
- Exported or inline entry points: `TSB_LOAD_TAG_HIGH`, `TSB_CAS_TAG_HIGH`, `TSB_STORE`, `TSB_LOAD_QUAD`.
- Important data structures/types: `tsb_ldquad_phys_patch_entry`, `tsb_phys_patch_entry`.

## Control Flow
This header mainly defines how virtual addresses are split into page-table levels and how entries are encoded. The operational flow is compile-time driven: MM code uses the macros and inline helpers here to build, decode, and validate mappings without knowing the raw SPARC bit layout.

## Dependencies
- Direct includes: none; callers must arrive with the right basic type and platform context already available.
- Several symbols are declarations only, so link-time satisfaction from other SPARC objects is required.

## Integration Points
Its integration points are the subsystems named by its includes and externs: other SPARC architecture code includes this header to share one low-level contract instead of duplicating register layouts or helper prototypes.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.
- MM-related mistakes here are likely to fail as boot-time hangs, translation faults, or very hard-to-debug data corruption.

## Test/Build Signals
This is a SPARC header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it.
