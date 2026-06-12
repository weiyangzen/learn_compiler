# Research: sources/linux/arch/xtensa/variants/dc233c/include/variant/tie.h

## Purpose
This generated header describes the `dc233c` variant's optional architectural state and save-area layout in a macro-friendly declarative format.

## Important APIs/Data Structures
- `XCHAL_CP_NUM` is `1`, exposing `CP7` named `XTIOP` with zero save-area size.
- `XCHAL_NCP_SA_SIZE` is `32` bytes, 4-byte aligned; `XCHAL_TOTAL_SA_SIZE` is also `32`.
- `XCHAL_NCP_SA_LIST(s)` enumerates `threadptr`, `acclo`, `acchi`, `m0`-`m3`, and `scompare1`.
- All `XCHAL_CPn_SA_LIST(s)` macros are empty, so no coprocessor state is saved despite the logical presence of `XTIOP`.
- `XCHAL_OP0_FORMAT_LENGTHS` supplies the instruction-format length table used by low-level instruction decoding helpers.

## Control Flow
The header has no runtime flow; it expands into data when a consumer supplies `XCHAL_SA_REG(...)`. That mechanism lets the same register list generate save-area tables, debug metadata, or other structural descriptions.

## Dependencies
It depends on the Xtensa HAL convention for `XCHAL_SA_REG` and on the matching `dc233c` `tie-asm.h` implementation. The feature set in [`core.h`](./core.h_research.md) explains why `THREADPTR`, MAC16, and `SCOMPARE1` appear here while boolean state does not.

## Integration Points
Thread-state allocators, context-switch support, and debugger/introspection code for `dc233c` use these constants and lists. The zero-length `CP7` declaration also informs code that enumerates coprocessor IDs.

## Risks
The generated interface looks similar to other variants but not identical: consumers must not infer a boolean-save block or a real coprocessor state area. Any mismatch between this list and `tie-asm.h` offsets will manifest as silent state corruption.

## Test/Build Signals
Successful expansion of the save-area lists and correct save-area sizing are the build-time signals. Runtime validation is preserving `THREADPTR`, MAC16, and conditional-store state while leaving nonexistent features untouched.
