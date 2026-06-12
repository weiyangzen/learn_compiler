# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/xgmi/xgmi_4_0_0_smn.h

## Purpose

`xgmi_4_0_0_smn.h` provides the SMN address for the XGMI 4.0.0 `XGMI0_PCS_GOPX16_PCS_ERROR_STATUS` register. It is a minimal address-map header for XGMI PCS error-status access.

The file allows consumers to use the symbolic macro `smnXGMI0_PCS_GOPX16_PCS_ERROR_STATUS` instead of the raw SMN address `0x11af0210`.

## Important APIs/Data Structures

There are no functions, structs, enums, or inline helpers. The exported API is one preprocessor macro guarded by `_xgmi_4_0_0_SMN_HEADER`:

`smnXGMI0_PCS_GOPX16_PCS_ERROR_STATUS` identifies the XGMI0 GOPX16 PCS error-status register address.

The companion bitfield definitions live in `xgmi_4_0_0_sh_mask.h`.

## Control Flow

This header has no runtime control flow. At compile time, the address macro substitutes into driver code. At runtime, consumers decide when to read or write the SMN address.

The expected access flow is to read the register through an SMN-aware AMDGPU helper, decode the returned 32-bit value using the XGMI 4.0.0 shift/mask header, and report or react to the decoded link errors.

## Dependencies

The file has no include dependencies. Its practical dependency is an SMN register access mechanism in the including code.

Correct interpretation depends on pairing the address with `xgmi_4_0_0_sh_mask.h`; the address alone does not describe field names, field widths, access type, or clear behavior.

## Integration Points

The header integrates with XGMI 4.0.0 link-health, RAS, and debug paths that inspect the XGMI0 GOPX16 PCS status register. It may be used anywhere the driver needs a stable symbolic name for this SMN address.

The `smn` prefix is the main integration cue: call sites should route access through SMN helpers rather than treating the value as a generic byte offset.

## Risks

The macro is a raw integer and carries no type information. Using it with the wrong hardware generation, the wrong register-access domain, or an incompatible shift/mask header can produce misleading diagnostics or unintended hardware access.

Because this file contains only the address, it also does not document whether writes are safe. Consumers must rely on the hardware register specification and companion field definitions before attempting clear or control operations.

## Test/Build Signals

Build signals are compile coverage from code that references `smnXGMI0_PCS_GOPX16_PCS_ERROR_STATUS`. The file itself has little syntax surface beyond the include guard and macro.

Runtime signals include successful SMN reads from `0x11af0210` on matching XGMI 4.0.0 hardware, decoded error bits matching expected link behavior, and absence of register-access faults in XGMI diagnostics.
