# Research: sources/linux/arch/xtensa/variants/fsf/include/variant/tie.h

## Purpose
This generated header is the declarative TIE/save-area description for the `fsf` variant. Unlike most of the other variants in this work item, it declares no coprocessor or non-coprocessor save state at all.

## Important APIs/Data Structures
- `XCHAL_CP_NUM` is `0`, and all coprocessor save-area sizes are zero.
- `XCHAL_NCP_SA_SIZE` is `0`, `XCHAL_TOTAL_SA_SIZE` is `0`, and both alignments are `1`.
- `XCHAL_NCP_SA_NUM` is `0`, and every `XCHAL_*_SA_LIST(s)` macro expands to nothing.
- `XCHAL_OP0_FORMAT_LENGTHS` remains present for instruction-length decoding, even though there is no extra architectural state metadata.

## Control Flow
There is no runtime behavior here. Expansion is effectively a no-op for save-area consumers because the state lists are empty and the sizes are zero.

## Dependencies
The header depends on the generic Xtensa HAL list-expansion conventions, but it contributes almost no payload beyond zeros. It is still expected to match the companion `fsf` `core.h` and `tie-asm.h`.

## Integration Points
This file tells generic context-save allocators that no extra save area is needed for `fsf`. It therefore influences task-structure sizing, debugger metadata generation, and any generic TIE-state plumbing.

## Risks
The biggest risk is inconsistency with [`tie-asm.h`](./tie-asm.h_research.md), which does save `THREADPTR`. If one component sizes thread state from this file while another emits save code from `tie-asm.h`, the result can be memory corruption or truncated saves.

## Test/Build Signals
Build-time success is weak evidence here because an all-zero description is easy to compile. The key signal is consistency checking between this file and `tie-asm.h`; without that, runtime context-save behavior on `fsf` is suspect.
