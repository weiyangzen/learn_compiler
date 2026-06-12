# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/wafl/wafl2_4_0_0_smn.h

## Purpose

`wafl2_4_0_0_smn.h` provides the SMN address for the WAFL 2.4.0.0 `PCS_GOPX1_0_PCS_GOPX1_PCS_ERROR_STATUS` register. It is an address-map header, not an implementation file.

The header lets driver code refer to `smnPCS_GOPX1_0_PCS_GOPX1_PCS_ERROR_STATUS` instead of embedding the raw address `0x11cf0210` at each call site.

## Important APIs/Data Structures

There are no functions, data structures, or inline helpers. The exported API is one macro guarded by `_wafl2_4_0_0_SMN_HEADER`:

`smnPCS_GOPX1_0_PCS_GOPX1_PCS_ERROR_STATUS` maps the WAFL GOPX1 PCS error-status register to SMN address `0x11cf0210`.

The field layout for the value at this address is supplied separately by `wafl2_4_0_0_sh_mask.h`.

## Control Flow

This file has no runtime control flow. At compile time, the macro expands to a constant address. Runtime behavior appears only in consumers that pass the address to SMN read/write helpers.

A typical consumer flow is to read this SMN address, decode the returned value using the WAFL 2.4.0.0 shift/mask header, and optionally write a documented clear bit if the hardware requires clearing an accumulated condition.

## Dependencies

The header has no direct include dependencies and relies only on the C preprocessor. Its external dependency is the AMDGPU SMN access path used by consumers.

The address is meaningful only with the matching ASIC/register generation. For value decoding, consumers must use `wafl2_4_0_0_sh_mask.h`.

## Integration Points

The integration point is WAFL PCS error handling for hardware using the 2.4.0.0 register map. Diagnostic, RAS, or link-health code can use this address to inspect the GOPX1 PCS status register.

The `smn` prefix communicates that this is a System Management Network address, so it should be used with SMN-aware accessors rather than unrelated MMIO offset helpers.

## Risks

The risk is address-domain misuse. Passing this constant to the wrong accessor, using it on the wrong ASIC revision, or pairing it with masks from another register can produce invalid reads or accidental writes to unrelated hardware state.

Because the header exposes a raw numeric macro, the compiler cannot distinguish this address from any other integer. Safety depends on convention and correct call-site selection.

## Test/Build Signals

Build validation is macro-resolution coverage in any driver code that includes the header. Syntax risk is low because the file contains only an include guard and one definition.

Runtime validation requires matching hardware or register-map tests. Useful signals include successful reads from `0x11cf0210`, decoded PCS error fields that match the shift/mask companion header, and no access faults during WAFL link diagnostic paths.
