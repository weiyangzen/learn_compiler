# Research: sources/gcc/libgrust/rustc-lib/core/src/num/shells/isize.rs

## Purpose
This file is the compatibility shell for pointer-sized signed integer constants.

## Important APIs/Data Structures
- `int_module! { isize }` generates:
  - `pub const MIN: isize`
  - `pub const MAX: isize`

## Control Flow
- No runtime logic; compile-time macro expansion only.

## Dependencies
- Depends on `shells/int_macros.rs`.
- Uses primitive `isize::MIN` and `isize::MAX`, whose actual width is target-dependent.

## Integration Points
- Exposes module-level constants that track the pointer width selected by the target, complementing the width-specific primitive impls in `num/mod.rs`.

## Risks
- Although the file is trivial, `isize` is target-width-sensitive, so incorrect assumptions in downstream users about fixed size remain a portability risk.

## Test/Build Signals
- Coverage comes from generated docs and any compatibility code using `core::isize::MIN/MAX` across multiple targets.
