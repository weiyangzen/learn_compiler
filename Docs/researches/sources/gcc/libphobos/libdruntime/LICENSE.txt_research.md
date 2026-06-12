# Research: sources/gcc/libphobos/libdruntime/LICENSE.txt

## Purpose
This file carries the Boost Software License 1.0 text for druntime material that is distributed under Boost terms instead of the GCC runtime exception path used by much of the surrounding repository.

## Important APIs/data structures
- No code APIs or data structures.
- The operative structure is the license grant, attribution requirement, and warranty disclaimer.

## Control flow
- There is no executable control flow.
- Its practical flow is packaging and compliance: copies of covered source or derivative source forms must retain the notice.

## Dependencies
- Depends only on downstream packaging, redistribution, and source attribution processes.
- Referenced indirectly by druntime files that state “See accompanying file LICENSE”.

## Integration points
- Serves as the legal anchor for Boost-licensed druntime-originated sources such as small C shims and imported runtime support code.
- Important for distributors splitting `libphobos` artifacts away from the full GCC source tree.

## Risks
- Easy to overlook because nearby files often carry GPL + Runtime Library Exception headers instead.
- If redistributed without this text where required, downstream consumers can lose provenance clarity for mixed-license components.

## Test/build signals
- No build logic.
- Signal is purely documentary: presence of the file and matching references in source headers.
