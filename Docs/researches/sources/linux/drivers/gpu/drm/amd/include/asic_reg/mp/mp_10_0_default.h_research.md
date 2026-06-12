# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mp/mp_10_0_default.h

## Purpose

This header provides default reset values for the MP 10.0 SMN register symbols used by AMDGPU's MP/SMU register access code. It is a generated register-description companion to the MP 10.0 offset and shift/mask headers: this file does not define register addresses or bit layouts, only the default value associated with each named register.

The covered address blocks are `mp_SmuMp0_SmnDec` and `mp_SmuMp1_SmnDec`. Both expose C2P mailbox registers `C2PMSG_32` through `C2PMSG_103`, interrupt handler support registers, and MP1 additionally exposes `FPS_CNT`.

## Important APIs/Data Structures

- Header guard: `_mp_10_0_DEFAULT_HEADER`.
- Default-value macros use the generated pattern `mm<register>_DEFAULT`.
- `mmMP0_SMN_C2PMSG_32_DEFAULT` through `mmMP0_SMN_C2PMSG_103_DEFAULT` all resolve to `0x00000000`.
- `mmMP1_SMN_C2PMSG_32_DEFAULT` through `mmMP1_SMN_C2PMSG_103_DEFAULT` all resolve to `0x00000000`.
- `mmMP0_SMN_IH_CREDIT_DEFAULT`, `mmMP0_SMN_IH_SW_INT_DEFAULT`, and `mmMP0_SMN_IH_SW_INT_CTRL_DEFAULT` are all zero.
- `mmMP1_SMN_IH_CREDIT_DEFAULT`, `mmMP1_SMN_IH_SW_INT_DEFAULT`, `mmMP1_SMN_IH_SW_INT_CTRL_DEFAULT`, and `mmMP1_SMN_FPS_CNT_DEFAULT` are all zero.

There are no C structs, functions, inline helpers, or enums in this file. The macro table itself is the data structure.

## Control Flow

There is no runtime control flow. The preprocessor includes or skips the file through the header guard, and consumers use the macros as compile-time constants. Any reset checking or initialization logic lives in callers that include this header.

## Dependencies

The file has no `#include` dependencies. Its useful meaning depends on sibling generated metadata:

- `mp_10_0_offset.h` maps the same `mmMP*_SMN_*` names to register offsets and base indices.
- `mp_10_0_sh_mask.h` maps those registers to bitfield shifts and masks.

The macro names assume AMDGPU register-access conventions where `mm` symbols represent memory-mapped register identifiers.

## Integration Points

This header integrates with code that needs MP 10.0 register reset/default knowledge, usually alongside the corresponding offset and mask headers. It can support diagnostics, generated register tables, state dumps, or sanity checks that compare hardware-visible values against expected defaults.

The C2P mailbox default of zero is significant because mailbox protocols often treat nonzero values as commands, responses, flags, or payload data. The zero defaults also make interrupt state registers appear clear after reset unless firmware or hardware updates them.

## Risks

- Every defined default is zero, so a stale or incorrectly generated default can be hard to notice by inspection.
- The file only covers `C2PMSG_32..103`; lower-numbered message registers are not represented here even though related mask metadata exists elsewhere.
- The MP0 block lacks `FPS_CNT`, while the MP1 block includes it. Consumers should not infer register symmetry beyond the macros present.
- Generated macro names are part of a broader AMDGPU register API. Renaming or deduplicating these definitions would break callers that include them by exact symbol.

## Test/Build Signals

This header is compile-time metadata. Build validation comes from successful preprocessing and compilation of AMDGPU sources that include MP 10.0 register headers. There are no direct unit tests in the file. Useful signals are absence of duplicate macro warnings, successful resolution of `*_DEFAULT` symbols, and consistency checks against the sibling offset and shift/mask headers.
