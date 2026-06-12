# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mp/mp_15_0_0_sh_mask.h

## Purpose

This generated AMDGPU ASIC register header defines bitfield shifts and masks for MP 15.0.0 management-processor registers. It complements `mp_15_0_0_offset.h`, which supplies register offsets and base indices.

The file covers MPASP SMN fields, MP1 SMN fields, and MP1 public CRU firmware flags. It is macro-only and contains no executable code.

## Important APIs/Data Structures

The public API is preprocessor definitions:

- Header guard: `_mp_15_0_0_SH_MASK_HEADER`.
- `MPASP_SMN_C2PMSG_60` through `MPASP_SMN_C2PMSG_79`, plus `100-103` and `109`, define full-width `CONTENT` fields with shift `0x0` and mask `0xFFFFFFFFL`.
- `MPASP_SMN_IH_CREDIT` defines `CREDIT_VALUE` at bits 0-1 and `CLIENT_ID` at bits 16-23.
- `MPASP_SMN_IH_SW_INT` defines `ID` at bits 0-7 and `VALID` at bit 8.
- `MPASP_SMN_IH_SW_INT_CTRL` defines `INT_MASK` at bit 0 and `INT_ACK` at bit 8.
- `MP1_SMN_C2PMSG_0` through `MP1_SMN_C2PMSG_127` define full-width `CONTENT` fields.
- `MP1_SMN_IH_CREDIT`, `MP1_SMN_IH_SW_INT`, and `MP1_SMN_IH_SW_INT_CTRL` mirror the MPASP interrupt-helper layouts.
- `MP1_SMN_FPS_CNT__COUNT` and `MP1_SMN_EXT_SCRATCH0` through `MP1_SMN_EXT_SCRATCH31__DATA` are full-width 32-bit fields.
- `MP1_CRU1_MP1_FIRMWARE_FLAGS` exposes `INTERRUPTS_ENABLED` at bit 0 and `RESERVED` across bits 1-31.

Notably, this mask header does not define field macros for the public MPASP PCRU C2P registers that appear in the offset header. Consumers may treat those as full payload registers by protocol, but this file does not provide named `MPASP_PCRU1_*` masks.

## Control Flow

There is no runtime control flow. Driver code includes the header, reads or writes offsets from `mp_15_0_0_offset.h`, and uses these constants to extract or prepare register fields.

Full-width C2P and scratch fields pass all 32 bits through. Interrupt helper and firmware flag fields require normal mask-and-shift handling and careful preservation of unrelated bits.

## Dependencies

The header has no includes and depends only on macro expansion. Its practical dependencies are the matching MP 15.0.0 offset header and AMDGPU register-access helpers that know how to apply generated masks and shifts.

The file assumes conventional 32-bit register field operations. The `L` suffix on masks means callers should avoid narrowing these constants in contexts where signedness or width would alter bit operations.

## Integration Points

Integration points include MP1 firmware mailbox code, MPASP mailbox code, software interrupt handling, scratch-data exchange, FPS/counter sampling, and firmware flag inspection. The MPASP and MP1 interrupt helper fields have parallel layouts, allowing shared helper logic if the caller supplies the correct register namespace.

The absence of MPASP public PCRU masks is also an integration signal: code using `regMPASP_PCRU1_MPASP_C2PMSG_64` through `71` from the offset header cannot rely on matching field names in this file.

## Risks

The primary risk is misusing generation-specific field coverage. MP 15.0.0 MPASP mask coverage differs from MP 14.0.2; code copied across generations may reference missing macros or, worse, use the wrong hardware block if names are adjusted mechanically.

Interrupt fields may be side-effectful. Writing `VALID`, `INT_ACK`, or `INT_MASK` values requires protocol-aware sequencing so a read-modify-write does not drop or spuriously acknowledge an interrupt.

Full-width `CONTENT` and `DATA` fields do not reveal message format. Firmware protocol definitions outside this header determine which bits are command IDs, parameters, status, or scratch data.

## Test/Build Signals

Compiler coverage catches syntax and referenced macro availability. Static checks can verify MP1 C2P and scratch range continuity, compare MPASP mask coverage against the offset header, and confirm non-full-width masks match the documented bit positions.

Runtime validation requires MP 15.0.0 hardware or simulation exercising MP1/MPASP C2P mailboxes, software interrupt credit and acknowledgement flows, scratch registers, FPS counter reads, and firmware flag handling.
