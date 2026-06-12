# Research: sources/linux/drivers/gpu/drm/amd/display/dc/bios/bios_parser_helper.h

## Purpose

`bios_parser_helper.h` declares shared BIOS image and scratch-register helpers and provides the `GET_IMAGE` convenience macro used throughout the parser implementations.

## Important APIs/Data Structures

The APIs are `bios_get_image`, `bios_is_accelerated_mode`, `bios_set_scratch_acc_mode_change`, and `bios_set_scratch_critical_state`. The macro `GET_IMAGE(type, offset)` casts a bounded BIOS image read into `type *` using `&bp->base` and `sizeof(type)`.

## Control Flow

There is no standalone runtime control flow in the header. The `GET_IMAGE` macro injects a dependency on a local variable named `bp` in the calling scope, and all parser table-reading flows depend on that convention.

## Dependencies

The header forward-declares `struct bios_parser` and references `struct dc_bios`, `uint8_t`, `uint32_t`, and `bool` through the include environment of its consumers. It is included by parser internal type headers and parser C files.

## Integration Points

Both `bios_parser.c` and `bios_parser2.c` use `GET_IMAGE` for fixed-size BIOS table reads. Their variable-array readers call `bios_get_image` directly when they need `struct_size(...)` or computed sizes. Scratch helpers are installed in parser vtables or wrapped by parser-specific functions.

## Risks

`GET_IMAGE` is convenient but implicit: it requires a local `bp` variable with a `base` member and always reads exactly `sizeof(type)`, which is not enough for variable-length records or arrays. Misusing it on variable-size BIOS tables can validate only the header prefix before later code reads beyond the checked range. The header is also not fully self-contained with respect to all referenced types.

## Test/Build Signals

Successful builds of parser files verify the local `bp` convention and helper declarations. Static analysis should flag any `GET_IMAGE` use followed by access to variable-length trailing arrays without an additional size check.
