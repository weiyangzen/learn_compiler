# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/oss/oss_3_0_sh_mask.h

## Purpose

`oss_3_0_sh_mask.h` is a generated-style AMDGPU OSS 3.0 register field catalog. It exports C preprocessor constants for bit masks and bit shifts used to encode or decode fields inside OSS-related memory-mapped registers. The file itself contains no executable logic; its value is as a hardware contract between register access code and the OSS 3.0 interrupt, semaphore, SRBM, SDMA, HDP, and related register blocks.

The header is protected by `OSS_3_0_SH_MASK_H` and contains 3,633 `#define` entries. Each field normally appears as a pair named `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`, allowing driver code to isolate a field with the mask and then shift it to or from bit zero.

## Important APIs/Data Structures

This file does not define functions, structs, enums, or storage. Its public API is the macro namespace.

Important macro families include:

- `IH_*`: interrupt handler fields, including VMID-to-PASID lookup entries, ring-buffer control, read/write pointers, writeback addresses, doorbell read pointer controls, interrupt status, performance counters, DSM match controls, virtualization state, reset-incomplete controls, and client incomplete-interrupt permissions.
- `SEM_*`: semaphore and mailbox fields, including memory-client interface credits, virtual-function enable/reset state, mailbox client mapping, sideport/hostport enable bits, status bits, EDC configuration, and internal pipeline/chicken bits.
- `SRBM_*`: system register bus manager fields, including graphics address selection, status/busy bits, soft reset controls, debug snapshots, read-error attribution, interrupt mask/status/ack fields, firewall error source/address fields, credit recover/reset bitmaps, clock enable timing, and readiness overrides.
- `SDMA0_*` and `SDMA1_*`: two large, parallel SDMA register field sets covering ring-buffer controls, context status, virtual addresses, power controls, clock controls, public register attributes, context register type fields, performance counters, power gating, and status fields.
- `HDP_*`: host data path fields for host path controls, memory I/O, non-surface info, XDP flush/status/debug, BAR configuration, peer-to-peer BAR state, address configuration, cache-control, and tiling configuration.
- Smaller families such as `CP_CONFIG`, `UVD_CONFIG`, `VCE_CONFIG`, `CC_SYS_*`, `GC_USER_*`, `CLIENT*`, `SYS_GRBM_*`, and miscellaneous OSS security/debug identifiers provide field definitions for adjacent OSS-facing blocks.

The naming convention is the main data model:

- `*_MASK` values identify the bits occupied by a hardware field in a 32-bit register.
- `*__SHIFT` values identify the low-bit position of that field.
- Single-bit fields use masks such as `0x1`, while register-wide fields use `0xffffffff`.
- Repeated fields, such as VMID LUTs, SDMA0/SDMA1 pairs, BAR0-BAR7 fields, and MCC/MCD readiness bits, encode hardware replication by repeating the same mask/shift pattern under different register names.

## Control Flow

There is no runtime control flow in this header. At compile time, source files include it and then use its macros in register access expressions.

The intended data flow is:

1. Driver code reads or prepares a register value associated with an OSS 3.0 register.
2. For extraction, the code applies a `*_MASK` and shifts by the matching `*__SHIFT`.
3. For insertion, the code shifts a field value by `*__SHIFT`, masks it with `*_MASK`, and combines it into the register word.
4. The resulting value is written to or interpreted from the hardware register by code outside this header.

Because the file is purely declarative, ordering mostly follows hardware register-block organization rather than C dependency order.

## Dependencies

The file has no include dependencies beyond the C preprocessor. It depends semantically on AMD OSS 3.0 hardware register documentation and on companion address/offset headers that provide register addresses for the fields described here.

Consumers are expected to pair these field definitions with register offset macros from OSS register offset headers and with low-level AMDGPU register read/write helpers. This file does not include those helpers or offsets directly.

## Integration Points

The integration point is AMDGPU ASIC register programming. Code configuring interrupt rings can combine fields such as `IH_RB_CNTL__RB_ENABLE_MASK`, `IH_RB_CNTL__RB_SIZE_MASK`, `IH_RB_CNTL__WPTR_WRITEBACK_ENABLE_MASK`, and `IH_RB_CNTL__MC_VMID_MASK` with the address macro for `IH_RB_CNTL` from a matching offset header. Diagnostic paths can use `IH_STATUS`, `SRBM_STATUS`, `SRBM_READ_ERROR`, `SRBM_FIREWALL_ERROR_*`, and `HDP_XDP_*` fields to interpret hardware state.

The file also supports virtualization and reset paths through `IH_ACTIVE_FCN_ID`, `IH_VIRT_RESET_REQ`, `SEM_ACTIVE_FCN_ID`, `SEM_VIRT_RESET_REQ`, `SRBM_SOFT_RESET`, and multiple VF status bitmaps. SDMA and HDP consumers use the SDMA0/SDMA1 and HDP field groups to configure queues, power states, BAR mappings, and flush behavior.

## Risks

The primary risk is hardware-definition drift. A wrong mask, shift, register-generation version, or pairing with the wrong offset header can silently program incorrect hardware bits. This is especially sensitive for reset, interrupt enable, firewall/error, virtualization, and power-management fields.

Because the file exposes many similar repeated macros, copy/paste or search-based changes can easily mix SDMA0 with SDMA1, ring 0 with another ring, or status fields with write-one-to-clear fields. Reserved fields such as `IH_ACTIVE_FCN_ID__RESERVED_MASK` also require care; consumers should not treat every exposed mask as a safe writable control.

The file does not encode field widths as typed data, so consumers must use the macros consistently. Compile-time success only proves the macro names exist, not that the selected ASIC generation is correct for the target device.

## Test/Build Signals

Useful validation signals are compile-time rather than unit-level: kernel or driver builds that include OSS 3.0 AMDGPU register paths should fail if macro names are missing or malformed. Static checks can also confirm that mask/shift pairs exist for each field and that all macros remain inside the `OSS_3_0_SH_MASK_H` include guard.

Runtime validation would come from hardware bring-up, interrupt-ring initialization, reset handling, SDMA operation, HDP flush behavior, and diagnostics that read status/error registers. Since this header has no executable code, direct unit tests are unlikely; the strongest signal is successful AMDGPU compilation plus hardware or emulator register-access testing for the affected ASIC generation.
