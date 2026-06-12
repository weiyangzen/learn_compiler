# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mp/mp_14_0_2_sh_mask.h

## Purpose

This generated AMDGPU ASIC register header defines bit shift and mask constants for MP 14.0.2 management-processor registers. It complements `mp_14_0_2_offset.h`: the offset header locates registers, while this file describes field layout inside those registers.

The file covers MP1 SMN registers, MPASP SMN registers, and the MP1 public CRU firmware flags block.

## Important APIs/Data Structures

The public API is macro-only:

- Header guard: `_mp_14_0_2_SH_MASK_HEADER`.
- `MP1_SMN_C2PMSG_0` through `MP1_SMN_C2PMSG_127` define full-width `CONTENT` fields with shift `0x0` and mask `0xFFFFFFFFL`.
- `MP1_SMN_IH_CREDIT` has `CREDIT_VALUE` at bits 0-1 and `CLIENT_ID` at bits 16-23.
- `MP1_SMN_IH_SW_INT` has `ID` at bits 0-7 and `VALID` at bit 8.
- `MP1_SMN_IH_SW_INT_CTRL` has `INT_MASK` at bit 0 and `INT_ACK` at bit 8.
- `MP1_SMN_FPS_CNT__COUNT` is full-width.
- `MP1_SMN_PUB_CTRL__LX3_RESET` is a single-bit field at bit 0.
- `MP1_SMN_EXT_SCRATCH0` through `MP1_SMN_EXT_SCRATCH31` define full-width `DATA` fields.
- `MPASP_SMN_C2PMSG_*` defines full-width `CONTENT` fields for MPASP registers `32-39`, `60-89`, `100-103`, `109`, `115`, and `116`.
- MPASP interrupt helper macros mirror MP1 field layouts: `IH_CREDIT`, `IH_SW_INT`, and `IH_SW_INT_CTRL`.
- `MP1_CRU1_MP1_FIRMWARE_FLAGS` exposes `INTERRUPTS_ENABLED` at bit 0 and `RESERVED` across bits 1-31.

The macro names encode register, field, and whether the value is a shift or mask. No C structs or enums are declared.

## Control Flow

There is no runtime control flow in this header. At compile time, it lets code name bit positions rather than hard-code magic constants. At runtime, driver code reads or writes a register offset from `mp_14_0_2_offset.h` and applies this file's masks and shifts to isolate or set fields.

For full-width mailbox and scratch registers, the "field decode" step is effectively identity masking. For interrupt and control registers, callers must preserve unrelated bits when updating single fields such as `VALID`, `INT_ACK`, or `LX3_RESET`.

## Dependencies

The header has no includes and requires only the C preprocessor. Its practical dependency is the matching MP 14.0.2 offset header. It also depends on the AMDGPU coding convention that register-access helpers use `FIELD_PREP`, `FIELD_GET`, or equivalent mask/shift operations with generated `__SHIFT` and `_MASK` names.

## Integration Points

This file is consumed by MP firmware communication code, interrupt handling paths, and hardware initialization or reset paths that touch `MP1_SMN_PUB_CTRL__LX3_RESET`. It also supports MPASP-specific mailbox and interrupt paths, which are separate from MP1 despite sharing many field layouts.

The firmware flag register integrates with public CRU access, while SMN registers integrate with SMN base-indexed register access. Mixing those address domains would be a bug even though both appear in the same header.

## Risks

The most important risk is treating full-width `CONTENT` or `DATA` fields as self-describing. Their contents are protocol-defined by MP firmware, not by this header.

Single-bit controls such as `MP1_SMN_PUB_CTRL__LX3_RESET`, `MP1_SMN_IH_SW_INT_CTRL__INT_ACK`, and `MPASP_SMN_IH_SW_INT_CTRL__INT_ACK` may have side effects when written. Callers must use correct write sequencing and avoid read-modify-write patterns that accidentally acknowledge or mask interrupts.

This mask header includes an MPASP C2PMSG 119 asymmetry indirectly: the companion offset header has a base-index macro for `regMPASP_SMN_C2PMSG_119` without a visible matching address macro, while this mask header does not define `MPASP_SMN_C2PMSG_119` field macros. Generated-table consumers should not assume every base-index-like name has field macros.

## Test/Build Signals

Compilation verifies syntax and catches missing macro names referenced by code. Static checks can compare each non-full-width field mask against its shift and expected width, confirm that all MP1 C2P and scratch ranges are continuous, and compare MPASP field coverage with offset coverage.

Runtime signals include successful firmware mailbox exchange through MP1 and MPASP, correct software interrupt generation and acknowledgement, stable scratch register reads/writes, and correct behavior of `LX3_RESET` and firmware interrupt enable status on MP 14.0.2 hardware.
