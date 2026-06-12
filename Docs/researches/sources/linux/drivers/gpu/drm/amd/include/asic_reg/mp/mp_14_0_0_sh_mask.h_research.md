# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mp/mp_14_0_0_sh_mask.h

## Purpose

This generated AMDGPU ASIC register header provides bit shift and mask constants for MP 14.0.0 management-processor registers. It does not declare functions or storage; it gives consumers symbolic names for extracting or composing bitfields in SMN and public CRU register values.

The file covers `mp_SmuMp1Pub_CruDec` and `mp_SmuMp1_SmnDec`. The public CRU block exposes `MP1_CRU1_MP1_FIRMWARE_FLAGS`, while the SMN block covers MP1 C2P message registers, interrupt-helper registers, a frame/FPS counter, and external scratch registers.

## Important APIs/Data Structures

The public interface is entirely preprocessor macros:

- Header guard: `_mp_14_0_0_SH_MASK_HEADER`.
- `MP1_CRU1_MP1_FIRMWARE_FLAGS__INTERRUPTS_ENABLED__SHIFT` and `_MASK` identify bit 0 of the firmware flag register; `RESERVED` covers bits 1-31.
- `MP1_SMN_C2PMSG_0` through `MP1_SMN_C2PMSG_127` each expose a single `CONTENT` field with shift `0x0` and mask `0xFFFFFFFFL`, meaning the whole register is payload.
- `MP1_SMN_IH_CREDIT` splits the register into `CREDIT_VALUE` at bits 0-1 and `CLIENT_ID` at bits 16-23.
- `MP1_SMN_IH_SW_INT` defines an 8-bit `ID` at bits 0-7 and `VALID` at bit 8.
- `MP1_SMN_IH_SW_INT_CTRL` defines `INT_MASK` at bit 0 and `INT_ACK` at bit 8.
- `MP1_SMN_FPS_CNT__COUNT` and `MP1_SMN_EXT_SCRATCH0` through `MP1_SMN_EXT_SCRATCH31__DATA` are full-width 32-bit fields.

These macros are intended to be paired with an offset header for the same ASIC generation, where `reg...` macros provide the register address and `_BASE_IDX` selects the MMIO/SMN base.

## Control Flow

There is no runtime control flow. Compile-time inclusion makes the macro names available to C sources and other headers. At runtime, control flow lives in callers that read or write a register address and use these macros to shift, mask, test, or update individual fields.

The implied data flow is: select a register offset from the matching offset header, read or prepare a 32-bit register value, apply this file's `*_MASK` and `*_SHIFT` constants, then write or interpret the value according to the MP firmware protocol.

## Dependencies

The header has no `#include` directives and depends only on the C preprocessor. Its meaningful dependency is the naming contract shared with AMDGPU register-access code and the matching MP 14.0.0 offset definitions. Consumers must already know how to access SMN/public CRU registers and how to combine base index plus register offset.

## Integration Points

Integration happens through AMDGPU management-processor code that communicates with MP1 firmware via C2P message registers, interrupt helper registers, firmware flags, and scratch registers. The C2P and scratch macros are full-width because higher-level firmware protocols define the payload layout outside this header.

The file is also an integration boundary between generated ASIC register descriptions and hand-written driver logic. Naming consistency with the offset header is critical: for example, a caller that reads `regMP1_SMN_IH_SW_INT` expects the `MP1_SMN_IH_SW_INT__ID_MASK` and `VALID_MASK` names to match exactly.

## Risks

The main risk is silent hardware misprogramming if a mask, shift, or register-generation pairing is wrong. Since the macros compile as plain constants, many mistakes are not detected until register access fails on real hardware.

Full-width fields such as `C2PMSG_*__CONTENT_MASK` and `EXT_SCRATCH*__DATA_MASK` do not document protocol subfields; callers must not infer semantics from this header alone. Reserved bits in `MP1_CRU1_MP1_FIRMWARE_FLAGS` should be preserved unless hardware documentation says otherwise.

Another risk is generation mismatch. Including this MP 14.0.0 mask header with offsets for another MP version can produce compiling code that addresses the wrong hardware layout.

## Test/Build Signals

Build coverage is primarily preprocessor and compile coverage from AMDGPU sources that include the header. Useful static checks include verifying the header guard closes cleanly, macro names are unique in the translation unit, and every used `*_SHIFT` or `*_MASK` has a matching register offset in the selected ASIC generation.

Runtime confidence requires hardware or simulator paths that exercise MP1 firmware messaging, interrupt delivery/acknowledgement, firmware flag reads, FPS counter reads, and scratch register use. No standalone unit test is present in this header.
