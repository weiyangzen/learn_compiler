# Research: sources/linux/security/selinux/ss/ebitmap.h

## Purpose

This header defines the sparse extensible bitmap representation used across SELinux policy data structures.

## Important APIs/Data Structures

- `struct ebitmap_node` stores a start bit, an array of unsigned-long maps, and a next pointer.
- `struct ebitmap` stores the first node and `highbit`.
- Layout macros define node size, unit count, unit size, total node bit capacity, and node index/offset calculations.
- Inline iteration helpers include `ebitmap_start_positive()`, `ebitmap_next_positive()`, and `ebitmap_for_each_positive_bit()`.
- Public APIs cover equality, copy, intersection, containment, get/set, destroy, read/write, hash, and NetLabel conversion.

## Control Flow

Callers initialize with `ebitmap_init()`, mutate through `ebitmap_set_bit()`, iterate only positive bits with the iterator macro, and destroy with `ebitmap_destroy()`. Inline node helpers assert that bit indexes fall inside a node before reading, setting, or clearing map bits.

## Dependencies

The header depends on NetLabel type declarations and kernel bit operations/macros available through included kernel headers in users. NetLabel conversion stubs return `-ENOMEM` when NetLabel support is disabled.

## Integration Points

The structure is embedded in MLS levels, constraints, type/category sets, and other policy database objects. It is also used by context hashing and MLS dominance comparisons.

## Risks

`EBITMAP_NODE_SIZE` changes with word size, so serialized policy code must normalize through the implementation rather than exposing raw node layout. The disabled NetLabel stubs return allocation-style failures; callers must compile and handle feature-off paths correctly.

## Test/Build Signals

Build coverage should include 32-bit and 64-bit layouts and NetLabel on/off. Runtime tests should cover positive-bit iteration, get/set/clear, empty bitmaps, and highbit behavior.
