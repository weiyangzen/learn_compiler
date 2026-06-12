# Research: sources/linux/arch/xtensa/variants/de212/include/variant/tie.h

## Purpose
This header is the declarative save-area description for the `de212` variant's optional architectural state. It enumerates exactly which non-standard registers exist and how much space they require.

## Important APIs/Data Structures
- `XCHAL_CP_NUM` is `0`, so this variant has no coprocessor state management at all.
- `XCHAL_NCP_SA_SIZE` is `28` bytes with 4-byte alignment; `XCHAL_TOTAL_SA_SIZE` is `32` after padding.
- `XCHAL_NCP_SA_LIST(s)` enumerates `acclo`, `acchi`, `scompare1`, and `m0`-`m3`.
- Every `XCHAL_CPn_SA_LIST(s)` macro is empty.
- `XCHAL_OP0_FORMAT_LENGTHS` and `XCHAL_BYTE0_FORMAT_LENGTHS` provide instruction-length decode tables for this variant.

## Control Flow
The header has no runtime code. Consumers define `XCHAL_SA_REG(...)` and expand `XCHAL_NCP_SA_LIST(s)` to generate whatever structural metadata they need, such as save-area layouts or debugger tables.

## Dependencies
It depends on Xtensa HAL conventions for save-area list expansion and on the matching `de212` `tie-asm.h` implementation. The companion `core.h` explains why the list excludes `THREADPTR`, boolean state, and all coprocessor descriptors.

## Integration Points
Thread-state code, trap handling, and debugger/introspection facilities use this header to size and describe the non-coprocessor save area. It is the authoritative metadata layer above the concrete save/restore sequences in `tie-asm.h`.

## Risks
Consumers that assume every modern Xtensa Linux target has `THREADPTR` or a logical coprocessor will break on `de212`. The presence of padding from `28` to `32` bytes also means offset assumptions should come from the generated macros, not handwritten math.

## Test/Build Signals
Build-time signals are correct compilation of save-area consumers and alignment with `tie-asm.h`. Runtime validation is preserving MAC16 and `SCOMPARE1` state on `de212` without trying to save nonexistent thread-pointer or coprocessor state.
