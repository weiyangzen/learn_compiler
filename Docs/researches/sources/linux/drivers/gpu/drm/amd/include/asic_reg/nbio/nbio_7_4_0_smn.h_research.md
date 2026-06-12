# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_0_smn.h

## Purpose

This header provides SMN address constants for the AMD NBIO 7.4.0 register block used by the AMDGPU DRM driver. It is a generated-style register map header: it does not implement behavior, but gives stable symbolic names for memory-mapped/System Management Network register addresses in NBIO, PCIe, RAS, and IOHC-related blocks.

The file is protected by `_nbio_7_4_0_SMN_HEADER` and contains only preprocessor definitions. Its value is in allowing driver code to refer to hardware registers by semantic names such as `smnPCIE_PERF_COUNT_CNTL` or `smnRAS_GLOBAL_STATUS_LO` rather than embedding raw addresses at call sites.

## Important APIs/Data Structures

There are no C functions, structs, enums, or inline helpers in this file. The important interface is the macro set:

- `smnBIFL_RAS_CENTRAL_STATUS`: central BIF RAS status address under the `nbio_nbif0_bif_ras_bif_ras_regblk` block.
- `smnNBIF_MGCG_CTRL_LCLK`: NBIF medium-grain clock-gating control address for LCLK-related behavior.
- `smnCPM_CONTROL`, `smnPCIE_CNTL2`, `smnPCIE_CI_CNTL`: PCIe/control-plane register addresses.
- `smnPCIE_PERF_COUNT_CNTL` and the `smnPCIE_PERF_*` group: PCIe performance counter controls and count registers split across TXCLK and SCLK domains, plus event port select registers.
- `smnPCIE_RX_NUM_NAK` and `smnPCIE_RX_NUM_NAK_GENERATED`: PCIe receive NAK accounting registers.
- `smnIOHC_INTERRUPT_EOI`: IOHC interrupt end-of-interrupt register.
- `smnRAS_GLOBAL_STATUS_LO` and `smnRAS_GLOBAL_STATUS_HI`: low/high halves of global RAS status.

The macro values are absolute SMN addresses, grouped by comments that identify the originating address block and base address.

## Control Flow

This header has no runtime control flow. At compile time, including translation units receive macro substitutions for register addresses. Runtime behavior occurs only in users of these macros, typically through register read/write helpers elsewhere in the driver.

The organization implies three hardware access flows in consumers:

1. RAS status collection reads central and global RAS status registers.
2. PCIe diagnostics or performance monitoring programs counter-control registers, selects events/ports, and reads count registers.
3. Interrupt handling or bridge/IO hub control writes the IOHC EOI or related control registers.

## Dependencies

The file has no include dependencies and relies only on the C preprocessor. Its only dependency contract is external: consumers must include it in a context where SMN register access helpers know how to use absolute SMN addresses.

Because the header defines plain macros, it does not impose type checking. The address constants are expected to be passed to AMDGPU/NBIO register access paths that understand SMN addressing.

## Integration Points

The header integrates with ASIC-specific AMDGPU code for NBIO 7.4.0. Likely integration points include:

- NBIO initialization and clock/power management code using `smnNBIF_MGCG_CTRL_LCLK`, `smnCPM_CONTROL`, and PCIe control registers.
- PCIe performance or diagnostics code using the `smnPCIE_PERF_*` and NAK counter definitions.
- RAS error reporting paths using `smnBIFL_RAS_CENTRAL_STATUS` and `smnRAS_GLOBAL_STATUS_*`.
- Interrupt or IO hub code that signals completion through `smnIOHC_INTERRUPT_EOI`.

The naming convention uses the `smn` prefix, which distinguishes these addresses from indexed MMIO or packetized register definitions in adjacent AMD register-map headers.

## Risks

The main risk is address drift: if a register address is wrong for NBIO 7.4.0, consumers may read meaningless data or write to the wrong hardware register. Since the macros are untyped numeric constants, compile-time checks cannot catch register-domain mistakes.

Another risk is accidental reuse across the wrong ASIC generation. The header name encodes `7_4_0`; using these constants for another NBIO revision may silently misprogram hardware if the address map differs.

The performance counter group also has ordering and pairing assumptions. Consumers must match each control register with the correct count registers and clock domain; the header exposes names but does not enforce correct sequencing.

## Test/Build Signals

Build coverage comes from any AMDGPU translation unit that includes this header and references the macros. Since it only contains macro definitions, syntax failures would appear as ordinary C preprocessing or compilation errors.

Runtime validation requires hardware or emulation paths that exercise NBIO 7.4.0 register reads/writes. Useful signals include successful AMDGPU probe on matching hardware, correct PCIe/RAS telemetry, absence of register access faults, and expected performance counter or NAK counter behavior when those paths are enabled.
