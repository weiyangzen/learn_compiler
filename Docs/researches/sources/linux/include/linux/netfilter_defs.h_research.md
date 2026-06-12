# Research: sources/linux/include/linux/netfilter_defs.h

## Purpose
Acts as a small compatibility wrapper that includes the public netfilter definitions needed by kernel code.

## Important APIs/Data Structures
This file primarily provides include-guarded access to `linux/netfilter.h`; it does not define its own substantial structures or functions.

## Control Flow
There is no local control flow. Inclusion makes netfilter constants, verdicts, and hook definitions available to dependent code.

## Dependencies
Depends directly on `linux/netfilter.h`.

## Integration Points
Used by code that wants historical or common netfilter definitions through this wrapper path.

## Risks
The main risk is assuming this header owns definitions that actually come from `linux/netfilter.h`; changes must be made in the real provider, not here.

## Test/Build Signals
Compile-only coverage is sufficient. Any failure would appear as missing netfilter types/constants in users including this wrapper.
