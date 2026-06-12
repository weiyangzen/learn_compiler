# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mp/mp_10_0_sh_mask.h

## Purpose

This header defines MP 10.0 register bitfield shifts and masks for AMDGPU MP/SMU register access. It complements the MP 10.0 offset and default headers by describing how to pack and extract fields once a register has been selected.

The file covers multiple MP-related address blocks, including SMN-decoded MP0/MP1 C2P message registers and public CRU-decoded MP0/MP1 mailbox and interrupt registers.

## Important APIs/Data Structures

- Header guard: `_mp_10_0_SH_MASK_HEADER`.
- Field shift macros use the pattern `<REGISTER>__<FIELD>__SHIFT`.
- Field masks use the pattern `<REGISTER>__<FIELD>_MASK`.
- SMN C2P mailbox content fields:
  - `MP0_SMN_C2PMSG_32..103__CONTENT` and `MP1_SMN_C2PMSG_32..103__CONTENT` use shift `0x0` and mask `0xFFFFFFFFL`.
- SMN interrupt fields:
  - `MP*_SMN_IH_CREDIT` has `CREDIT_VALUE` at shift `0x0` with mask `0x00000003L`, and `CLIENT_ID` at shift `0x10` with mask `0x00FF0000L`.
  - `MP*_SMN_IH_SW_INT` uses `VALID` at shift `0x0` with mask `0x00000001L`, and `ID` at shift `0x1` with mask `0x000001FEL`.
  - `MP*_SMN_IH_SW_INT_CTRL` uses `SW_TRIG_MASK` at shift `0x0` and `SW_INT_ACK` at shift `0x8`.
  - `MP1_SMN_FPS_CNT__COUNT` is a full 32-bit count field.
- Public CRU-style fields:
  - `MP0_ACTIVE_FCN_ID` and `MP1_ACTIVE_FCN_ID` expose `VFID` bits and a high `VF` bit.
  - Public `MP0_IH_*` and `MP1_IH_*` interrupt fields use `ID` at shift `0x0` and `VALID` at shift `0x8`, unlike the SMN interrupt layout.
  - `MP1_FIRMWARE_FLAGS` exposes `INTERRUPTS_ENABLED` and a `RESERVED` field.
  - Public `MP1_C2PMSG_0..103`, `MP1_P2CMSG_0..3`, `MP1_P2CMSG_INTEN`, and `MP1_P2CMSG_INTSTS` define mailbox and interrupt-status field masks.

No executable APIs or structs are present; the macro table is the register field schema.

## Control Flow

There is no runtime control flow. Consumers compose control flow by reading a register, masking and shifting fields defined here, then writing an updated value through offset macros from the matching offset header.

## Dependencies

The header has no direct include dependencies. It depends on exact naming alignment with MP 10.0 register offset definitions and with AMDGPU helper macros that expect the `__SHIFT` and `_MASK` suffix conventions.

The SMN register subset aligns with `mp_10_0_offset.h`; the public CRU-style field definitions include additional public mailbox symbols whose offsets are not in the MP 10.0 offset header listed for this work item.

## Integration Points

This file integrates with mailbox command paths, interrupt handling paths, virtualization-related function identification, and firmware-status handling. The full-width `CONTENT` fields are used as raw payload registers. The `IH_CREDIT`, `IH_SW_INT`, and `IH_SW_INT_CTRL` fields are used to manage interrupt client credit, software interrupt generation, masking, and acknowledgement.

The distinct SMN and public interrupt layouts are important integration boundaries. SMN `IH_SW_INT` uses `VALID` bit 0 and a narrower shifted `ID`, while public `IH_SW_INT` uses `ID` in bits 0..7 and `VALID` at bit 8.

## Risks

- Mixing SMN and public `IH_SW_INT` masks would corrupt interrupt IDs or valid bits because the layouts differ.
- Full-width mailbox masks do not constrain payload values; protocol validation must be implemented by callers or firmware.
- The file is large and repetitive, so generated omissions or duplicated definitions could compile but change register behavior.
- Some field sets describe public registers beyond the paired MP 10.0 offset file, so consumers need the correct offset source for those symbols.
- `L` suffix masks rely on C integer width behavior; callers should keep register values in appropriately sized unsigned types.

## Test/Build Signals

Build validation is successful compilation of AMDGPU code that uses these field symbols. Functional signals include correct SMU mailbox exchanges, correct software interrupt valid/ack behavior, correct interrupt status bit interpretation for `P2CMSG_INTSTS`, and register dump decoding that matches expected bit positions.
