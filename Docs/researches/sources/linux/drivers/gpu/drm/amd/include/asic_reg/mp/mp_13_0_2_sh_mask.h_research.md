# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_2_sh_mask.h

## Purpose

This generated AMDGPU register header describes bit-field shifts and masks for the MP 13.0.2 management processor register set. It does not define register offsets; it supplies field layout metadata that companion offset headers and driver register-access helpers can use when packing or extracting values from MP0 and MP1 SMN registers.

The dominant register family is `MP0_SMN_C2PMSG_*` and `MP1_SMN_C2PMSG_*`, the client-to-processor message mailbox registers used for host/firmware communication. Each mailbox register exposes a full-width `CONTENT` field with shift `0x0` and mask `0xFFFFFFFFL`, meaning callers treat the whole 32-bit register as payload rather than as multiple subfields.

## Important APIs/Data Structures

There are no C functions, structs, enums, or runtime data structures. The public interface is preprocessor macros guarded by `_mp_13_0_2_SH_MASK_HEADER`.

Important macro groups:

- `MP0_SMN_C2PMSG_32__CONTENT__SHIFT` through the MP0 C2PMSG range define the shift for 32-bit mailbox contents.
- `MP0_SMN_C2PMSG_*__CONTENT_MASK` defines full-register masks for MP0 mailbox payloads.
- `MP1_SMN_C2PMSG_*__CONTENT__SHIFT` and `MP1_SMN_C2PMSG_*__CONTENT_MASK` mirror the mailbox field layout for MP1.
- `MP1_SMN_IH_CREDIT__CREDIT_VALUE__SHIFT`, `MP1_SMN_IH_CREDIT__CLIENT_ID__SHIFT`, and their masks split the interrupt-handler credit register into a low two-bit credit value and an 8-bit client ID at bits 16-23.
- `MP1_SMN_IH_SW_INT__ID__SHIFT`, `MP1_SMN_IH_SW_INT__VALID__SHIFT`, and masks describe an 8-bit software interrupt ID plus a valid bit at bit 8.
- `MP1_SMN_IH_SW_INT_CTRL__INT_MASK__SHIFT`, `MP1_SMN_IH_SW_INT_CTRL__INT_ACK__SHIFT`, and masks describe interrupt masking and acknowledgement bits.
- `MP1_SMN_FPS_CNT__COUNT_*` and `MP1_SMN_EXT_SCRATCH*__DATA_*` define full-width count and scratch-register data fields.

## Control Flow

This file has no executable control flow. Its compile-time flow is a standard include guard followed by macro definitions and `#endif`.

Operationally, driver code that includes this header follows a two-step register-access pattern:

1. Select a register address from a matching MP 13.0.2 offset header or equivalent address source.
2. Use these `__SHIFT` and `_MASK` macros to compose writes or decode reads, especially for interrupt-control fields and full-width mailbox payloads.

## Dependencies

The header has no `#include` directives and does not depend on local types. Its practical dependency is the AMDGPU register-access convention that pairs `reg...` offset macros with `...__FIELD__SHIFT` and `...__FIELD_MASK` macros.

Because this work item includes only the sh/mask header for MP 13.0.2, any consumer still needs the correct MP 13.0.2 address definitions from elsewhere before these masks can be used for MMIO/SMN access.

## Integration Points

This file integrates with AMDGPU SMU/MP firmware communication code by naming the same MP0/MP1 registers used by generated offset headers. The C2PMSG macros are the key mailbox payload surface; the IH credit and software interrupt macros support firmware-to-host or host-to-firmware interrupt signaling.

The macro naming convention allows common helper macros to derive field operations mechanically, for example by combining a register symbolic name with `__CONTENT_MASK` or `__VALID__SHIFT`. The file is also an ASIC-version boundary: callers should include it only for MP 13.0.2 register layout.

## Risks

- Full-width mailbox masks hide semantic payload structure; mistakes in command IDs, arguments, or firmware protocols will not be caught by these macros.
- Mixing this MP 13.0.2 sh/mask header with offsets from another MP version can compile cleanly but target wrong addresses or unsupported fields.
- Interrupt fields have narrow masks; writing unmasked values into `IH_CREDIT`, `IH_SW_INT`, or `IH_SW_INT_CTRL` risks changing reserved bits.
- The `L` suffix on masks relies on normal C integer promotion rules; callers should still use the kernel's expected 32-bit register types when composing values.
- Generated headers are easy to edit mechanically but hard to validate by inspection, so any manual change risks desynchronizing from hardware specifications.

## Test/Build Signals

There are no direct unit tests in this header. Build coverage comes from compiling AMDGPU code that includes the MP 13.0.2 register definitions. Useful signals are successful preprocessing of include guards and macro names, absence of duplicate macro conflicts, and successful driver builds for configurations that enable AMDGPU MP/SMU support.

Runtime validation would come from firmware mailbox transactions, software interrupt delivery, and scratch/counter register reads on MP 13.0.2 hardware. Since this is a generated register map, hardware bring-up or register-access tests are more meaningful than isolated C tests.
