# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mp/mp_11_0_sh_mask.h

## Purpose

This header defines shift and mask constants for AMD MP 11.0.x management processor registers. It is a generated-style register description companion to an offset header: callers use register address macros from an offset file and these `__SHIFT`/`_MASK` macros to encode or decode bitfields in the 32-bit register values.

The file covers `mp_SmuMp0_SmnDec`, a long `mp_SmuMp1_SmnDec` block, MP1 public scratch/message registers, and two PMI fields. Most message registers expose their whole 32-bit payload as a single field; a smaller set of interrupt, virtualization, firmware, and control registers split the word into named fields.

## Important APIs/Data Structures

There are no functions or C data structures. The API surface is the macro namespace:

- `MP0_SMN_C2PMSG_32__CONTENT__SHIFT` through `MP0_SMN_C2PMSG_103__CONTENT_MASK` define full-word fields for MP0 SMN C2P mailbox registers.
- `MP1_SMN_C2PMSG_32__CONTENT__SHIFT` through `MP1_SMN_C2PMSG_103__CONTENT_MASK` define the same full-word mailbox pattern for MP1 SMN registers.
- `MP0_SMN_ACTIVE_FCN_ID__VFID_MASK`, `MP0_SMN_ACTIVE_FCN_ID__VF_MASK`, and the equivalent MP1 macros describe active virtual function identification bits: low 5 bits for `VFID` and bit 31 for `VF`.
- `MP*_SMN_IH_CREDIT` fields split interrupt-handler credit registers into `CREDIT_VALUE` at bits 1:0 and `CLIENT_ID` at bits 23:16.
- `MP*_SMN_IH_SW_INT` fields split software interrupt generation into an 8-bit `ID` and bit 8 `VALID`.
- `MP*_SMN_IH_SW_INT_CTRL` fields expose bit 0 `INT_MASK` and bit 8 `INT_ACK`.
- MP1 public-facing macros include `MP1_FIRMWARE_FLAGS`, `MP1_PUB_SCRATCH0..3`, `MP1_C2PMSG_0..31`, `MP1_SMN_FPS_CNT`, `MP1_SMN_PUB_CTRL`, and `MP1_SMN_EXT_SCRATCH0..7`.
- PMI definitions at the end expose `MP1_PMI_3_START__ENABLE` at bit 31 and `MP1_PMI_3_FIFO__DEPTH` in bits 11:0.

## Control Flow

The file has no runtime control flow. Its compile-time flow is simple inclusion guarded by `_mp_11_0_2_SH_MASK_HEADER`. Once included, all constants are globally available to preprocessor expressions and C code.

The effective usage flow is:

1. Select a register address from the matching MP 11.0 offset definitions.
2. Read or prepare a 32-bit register value.
3. Use the `*_MASK` constant to isolate or clear a field.
4. Use the matching `*__SHIFT` constant to align field values for extraction or insertion.

For the many `C2PMSG` and scratch fields, the shift is always `0x0` and the mask is `0xFFFFFFFFL`, so the field is the entire register value. The non-full-word fields require normal mask/shift discipline.

## Dependencies

This header depends only on the C preprocessor. It includes no other files and declares no types. Correct use depends on consumers pairing it with the correct MP 11.0 address/offset header; the masks alone do not identify register addresses or access mechanisms.

The macro names encode the register block and generation-specific layout. Consumers must not mix them casually with offset headers from other ASIC generations unless the register layout is intentionally identical.

## Integration Points

This file integrates with AMD GPU driver code that performs SMN/MMIO register access to the MP0 and MP1 management processor blocks. It is intended to be included by lower-level power management, SMU, interrupt, virtualization, reset, mailbox, or diagnostic paths that need symbolic register field definitions.

The register families suggest these integration points:

- Host-to-management-processor mailbox communication through `C2PMSG` content registers.
- Interrupt flow control through `IH_CREDIT`, `IH_SW_INT`, and `IH_SW_INT_CTRL`.
- SR-IOV or virtualization-aware code through `ACTIVE_FCN_ID`.
- Firmware readiness/interrupt enable tracking through `MP1_FIRMWARE_FLAGS`.
- Debug, firmware handoff, or scratch-state exchange through public and extended scratch registers.
- PMI FIFO/start control through the final PMI macros.

## Risks

- The header is generated-looking and very repetitive; manual edits are high risk because one wrong shift or mask silently corrupts hardware register programming.
- Full-word `CONTENT_MASK` definitions can obscure protocol semantics. The header defines width, not the meaning of mailbox payload values.
- MP 11.0-specific naming must stay aligned with the exact offset header used by the including code. A compatible-looking register in another generation may differ in presence, address, or field layout.
- Some macros use `L`-suffixed constants. On common Linux targets this is fine, but code should still treat these as 32-bit register fields and avoid unintended signed arithmetic around bit 31 masks such as `0x80000000L`.
- The file contains both SMN-style MP1 registers and MP1 public/PMI register fields, so prefix similarity can lead to selecting the wrong macro family.

## Test/Build Signals

Useful validation signals are compile-time rather than unit-test oriented:

- The include guard `_mp_11_0_2_SH_MASK_HEADER` prevents repeated macro definition within one translation unit.
- Consumers should build cleanly with no macro redefinition warnings when paired with the correct generated offset headers.
- Register field changes should be checked by compiling AMD GPU driver code that includes this header and by exercising hardware paths that read/write MP mailboxes, interrupt control registers, and scratch registers.
- No runtime tests were run for this research item; the file itself is a pure preprocessor register definition header.
