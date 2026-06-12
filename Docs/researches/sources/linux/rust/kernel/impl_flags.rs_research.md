# Research: sources/linux/rust/kernel/impl_flags.rs

## Purpose
This file defines the `impl_flags!` macro, a reusable generator for strongly typed bitflag masks and individual flag enums.

## Important APIs and Data Structures
- `impl_flags!` accepts a tuple struct mask type and an enum of individual flags.
- Generated mask type is `#[repr(transparent)]`.
- Generated flag enum is `#[repr($ty)]`.
- Generated conversions include `From<Flag> for Flags` and `From<Flags> for raw integer`.
- Generated operators include `|`, `|=`, `&`, `&=`, `^`, `^=`, and `!` for combinations of mask and individual flags.
- Generated helpers include `empty`, `all_bits`, `contains`, `contains_any`, and `contains_all`.

## Control Flow
The macro expands declarations into type definitions and operator implementations. Binary operations combine the underlying integer values. XOR and NOT mask their output with `all_bits()` so invalid bits are cleared for those operations. Containment checks compare masked bits against requested bits.

## Dependencies
The macro depends only on `core::convert` and `core::ops` paths, using fully qualified names. Users provide the raw integer type and flag values.

## Integration Points
The GPU buddy allocator uses this macro for allocation modifiers. Other kernel modules can use it to avoid open-coded flag wrapper boilerplate while preserving type distinction between a single flag and a mask.

## Risks
`BitOr` and `BitAnd` on mask values preserve whatever bits are present; only XOR and NOT explicitly mask to declared bits. If callers construct a mask with invalid bits through generated or manual constructors, containment methods may observe them. The macro does not generate a raw `from_bits` validator, so APIs must control raw conversions separately.

## Test/Build Signals
The documentation example exercises common operators and containment helpers. Compile-time expansion in downstream modules is the main build signal.
