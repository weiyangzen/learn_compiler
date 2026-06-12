# Research: sources/linux/arch/xtensa/variants/test_kc705_be/include/variant/tie.h

## Purpose
This generated header is the declarative save-area description for the `test_kc705_be` variant. It describes both standard optional state and the large `AudioEngineLX` coprocessor context required by the HiFi2-enabled core.

## Important APIs/Data Structures
- `XCHAL_CP_NUM` is `2`: `CP1` is `AudioEngineLX` and `CP7` is `XTIOP`.
- `XCHAL_CP1_SA_SIZE` is `120` bytes with 8-byte alignment; `CP7` still has zero save state.
- `XCHAL_NCP_SA_SIZE` is `36` bytes, and `XCHAL_TOTAL_SA_SIZE` is `160` bytes with 8-byte overall alignment.
- `XCHAL_NCP_SA_LIST(s)` enumerates `threadptr`, `acclo`, `acchi`, `br`, `scompare1`, and `m0`-`m3`.
- `XCHAL_CP1_SA_LIST(s)` enumerates six AudioEngine user registers, eight `aep` regfile registers, and four `aeq` regfile registers.
- `XCHAL_OP0_FORMAT_LENGTHS` and `XCHAL_BYTE0_FORMAT_LENGTHS` include 8-byte instruction forms, reflecting the extended encoding used by this audio-capable configuration.

## Control Flow
The header itself is declarative. Its lists are expanded by consumers that define `XCHAL_SA_REG(...)`, allowing one source of truth for save-area offsets, debug tables, and other metadata.

## Dependencies
It depends on the Xtensa HAL list-expansion protocol and on consistency with the executable save/restore macros in `tie-asm.h`. The feature set in [`core.h`](./core.h_research.md) explains why AudioEngineLX and boolean state appear here.

## Integration Points
Kernel task-state allocation, coprocessor management, debugger metadata, and exception-save logic all depend on these sizes and register lists. This is the metadata layer that enables proper HiFi2/AudioEngine context preservation on `test_kc705_be`.

## Risks
Because `CP1` carries a real 120-byte state block while `CP7` does not, generic code must distinguish logical coprocessor presence from save-area requirements. Alignment is also critical: `TOTAL_SA_ALIGN` rises to 8 because of the audio coprocessor block.

## Test/Build Signals
Build signals are successful expansion of both NCP and CP1 lists and correct save-area sizing. Runtime confidence comes from workloads that use AudioEngine registers while preemption, signal delivery, or exception entry occurs without corrupting DSP state.
