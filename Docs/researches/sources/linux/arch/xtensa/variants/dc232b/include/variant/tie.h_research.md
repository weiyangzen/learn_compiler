# Research: sources/linux/arch/xtensa/variants/dc232b/include/variant/tie.h

## Purpose
This generated header describes the `dc232b` variant's non-standard architectural state in a data-driven form. It is the source of truth for save-area sizing and register enumeration for optional Xtensa state.

## Important APIs/Data Structures
- `XCHAL_CP_NUM` is `1`, representing `CP7` named `XTIOP`, but that coprocessor has zero save-area size.
- `XCHAL_NCP_SA_SIZE` is `32` bytes with 4-byte alignment, and `XCHAL_TOTAL_SA_SIZE` is also `32`.
- `XCHAL_NCP_SA_LIST(s)` enumerates `acclo`, `acchi`, `m0`-`m3`, `scompare1`, and `threadptr`.
- All `XCHAL_CPn_SA_LIST(s)` macros are empty because no coprocessor requires state save.
- `XCHAL_OP0_FORMAT_LENGTHS` provides instruction-length decoding data; this older header does not publish the larger byte0 table present in newer variants.

## Control Flow
The file's behavior is entirely through macro expansion. A caller defines `XCHAL_SA_REG(...)` and expands `XCHAL_NCP_SA_LIST(s)` to derive structures, offsets, or debug metadata. There is no direct runtime logic.

## Dependencies
It depends on Xtensa HAL conventions for `XCHAL_SA_REG` and is paired with the matching `dc232b` `tie-asm.h` implementation. Consumers also rely on `core.h` for the broader feature matrix that justifies this state list.

## Integration Points
Any thread-state allocator, debugger metadata generator, or context-switch helper targeting `dc232b` uses this header. The `XTIOP` coprocessor declaration also informs generic coprocessor-management code that a logical coprocessor exists even though it has no state block.

## Risks
The mix of `CP_NUM == 1` with zero coprocessor save state can mislead generic code. The omission of `XCHAL_BYTE0_FORMAT_LENGTHS` compared with newer variants is another compatibility hazard if consumers assume the newer generated interface.

## Test/Build Signals
Build-time signals are correct compilation of save-area consumers and agreement with `tie-asm.h`. Runtime signals come from stable context switching with preserved MAC16 and thread-pointer state on `dc232b`.
