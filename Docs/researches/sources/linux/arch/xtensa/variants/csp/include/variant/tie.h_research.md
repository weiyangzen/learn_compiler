# Research: sources/linux/arch/xtensa/variants/csp/include/variant/tie.h

## Purpose
This generated header is the declarative TIE/save-area description for the `csp` Xtensa variant. It tells C and assembly consumers how much non-standard architectural state exists and how to describe that state symbolically.

## Important APIs/Data Structures
- Coprocessor metadata declares one logical coprocessor slot in use: `CP7` named `XTIOP`, but with zero save-area size.
- `XCHAL_NCP_SA_SIZE` is `36` bytes with 4-byte alignment; `XCHAL_TOTAL_SA_SIZE` is `48` bytes after padding.
- `XCHAL_NCP_SA_LIST(s)` enumerates `threadptr`, `acclo`, `acchi`, `br`, `scompare1`, and `m0`-`m3`.
- `XCHAL_CPn_SA_LIST(s)` macros are empty for all coprocessors, including `CP7`, because no coprocessor state needs saving.
- `XCHAL_OP0_FORMAT_LENGTHS` and `XCHAL_BYTE0_FORMAT_LENGTHS` describe instruction-length decoding for this variant.

## Control Flow
The header itself has no runtime behavior. Its main control surface is macro expansion: consumers define `XCHAL_SA_REG(...)`, expand the save-area lists they need, and derive structures, debug descriptions, or assembly metadata from the generated register records.

## Dependencies
It depends on generic Xtensa HAL consumers understanding the `XCHAL_SA_REG` calling convention. It is paired with the `csp` `core.h` feature matrix and the executable save/restore macros in `tie-asm.h`.

## Integration Points
Kernel context-save code, debugging helpers, and any code that sizes thread state blocks use these constants. The presence of `CP7` named `XTIOP` but zero-state save metadata is also an integration signal to coprocessor-management code.

## Risks
The generated metadata must exactly match `tie-asm.h`; otherwise offsets or sizes will diverge. Consumers can also over-assume that `CP_NUM == 1` means there is real coprocessor save state, which is false here because `XTIOP` has a zero-length state block.

## Test/Build Signals
Build-time signals are successful expansions of `XCHAL_NCP_SA_LIST` and correct sizing of save areas. Runtime signals come indirectly from correct task switching and exception unwinding on the `csp` core without losing `THREADPTR`, MAC16, boolean, or `SCOMPARE1` state.
