# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/athub/athub_4_1_0_sh_mask.h

## Purpose

This header is a generated register field map for AMD ATHUB 4.1.0. It does not define register addresses or executable logic; it defines bit shifts and masks for fields inside ATHUB XPB and RPB registers. Driver code can combine these macros with matching register-address headers to compose, update, or decode 32-bit MMIO register values without hard-coding field positions.

The file is organized around two address blocks named in comments: `athub_xpbdec` and `athub_rpbdec`. The XPB section covers routing, cache-line group, peer-to-peer BAR, peer system BAR, interface status, sticky status, reset/stall, performance, and unit-ID mapping fields. The RPB section covers shared virtual reset, memory power, pass-through/writeback behavior, arbitration, BIF/SDP/NBIF/DF port credit controls, ATS controls, and RPB performance counters.

## Important APIs/Data Structures

The public surface is entirely preprocessor constants:

- Include guard: `_athub_4_1_0_SH_MASK_HEADER`.
- Field shift macros: `<REGISTER>__<FIELD>__SHIFT`, such as `XPB_RTR_DEST_MAP0__DEST_OFFSET__SHIFT`.
- Field mask macros: `<REGISTER>__<FIELD>_MASK`, such as `XPB_RTR_DEST_MAP0__DEST_OFFSET_MASK`.
- Repeated indexed register families:
  - `XPB_RTR_SRC_APRTR0` through `XPB_RTR_SRC_APRTR13` expose `BASE_ADDR` fields.
  - `XPB_RTR_DEST_MAP0` through `XPB_RTR_DEST_MAP13` expose routing destination, aperture size, sideband, and offset fields.
  - `XPB_CLG_CFG0` through `XPB_CLG_CFG7` expose write-combine buffer, local-bus type, P2P BAR, and flush fields.
  - `XPB_P2P_BAR0` through `XPB_P2P_BAR7` and `XPB_PEER_SYS_BAR0` through `XPB_PEER_SYS_BAR13` expose peer mapping validity and address fields.
  - `XPB_CLG_GFX_UNITID_MAPPING0` through `XPB_CLG_GFX_UNITID_MAPPING7` and `XPB_CLG_MM_UNITID_MAPPING0` through `XPB_CLG_MM_UNITID_MAPPING3` map unit IDs to destination CLG numbers.
  - `RPB_PERFCOUNTER0_CFG` through `RPB_PERFCOUNTER3_CFG` expose performance counter selection, mode, enable, and clear fields.

The constants are typed as integer literals, commonly with an `L` suffix on masks. Masks are 32-bit field masks; shifts are hexadecimal bit offsets.

## Control Flow

There is no runtime control flow. The only compile-time flow is the include guard that prevents duplicate macro definitions within a translation unit.

Conceptually, consumers use the file in a read-modify-write sequence:

1. Read or initialize a 32-bit register value.
2. Clear a field using the corresponding `_MASK`.
3. Insert the shifted field value using the corresponding `__SHIFT`.
4. Write the composed value to the register address defined elsewhere.

For status and counter fields, the reverse pattern applies: mask the register value and shift it down to decode the field. For write-one-to-clear style names such as `XPB_STICKY_W1C`, callers must preserve hardware semantics outside this header.

## Dependencies

This header has no `#include` directives and depends only on the C preprocessor. It is meaningful only when paired with the corresponding ATHUB register-address definitions for the same ASIC generation. By itself, it cannot identify where a register lives in MMIO space.

The naming convention implies generated compatibility with AMDGPU register helper macros that expect `reg__field__SHIFT` and `reg__field_MASK` symbols. The header also depends on consumers using the correct ATHUB 4.1.0 generation; using these field layouts with another ATHUB generation risks writing valid-looking values into incompatible bit positions.

## Integration Points

The file integrates at the hardware register abstraction boundary. Typical integration points are AMDGPU code paths that program ATHUB routing and buffering behavior, configure peer-to-peer aperture mappings, handle GPU virtualization reset bits, tune RPB/XPB credits, or collect ATHUB performance counter data.

The XPB definitions support address routing and peer-memory setup: aperture source registers, destination maps, P2P BAR controls, peer system BARs, CLG matching, and unit-ID routing. The RPB definitions support inbound request buffering and fabric-facing controls: arbitration knobs, SDP/NBIF/DF port credits, BIF controls, ATS controls, and performance counter registers.

Because this file contains masks only, it must be used with a sibling address header and the driver's MMIO access wrappers. The clean boundary is: address headers select the register, this header selects the field, and driver logic supplies policy and sequencing.

## Risks

The largest risk is silent hardware misconfiguration from a field layout mismatch. These macros are compile-time constants, so a wrong ASIC-generation include can compile cleanly while shifting values into the wrong bits.

Indexed families also invite off-by-one assumptions. The file has 14 `XPB_RTR_*` entries, 8 `XPB_P2P_BAR*` entries, 14 `XPB_PEER_SYS_BAR*` entries, 8 GFX unit-ID mappings, and 4 MM unit-ID mappings. Driver loops must match those actual counts rather than infer a uniform 16-entry shape.

Several masks touch high bits, including full-width masks such as `XPB_STICKY__BITS_MASK` and high-bit flags such as `ATHUB_SHARED_VIRT_RESET_REQ__PF_MASK`. Callers should use unsigned 32-bit operations when composing values to avoid sign-extension or promotion surprises.

Field names such as `XPB_MISC_CFG__FIELDNAME0` through `FIELDNAME3` appear generic, which suggests either generated placeholder naming or incomplete semantic annotation. Consumers should treat them as hardware-contract names, not self-documenting policy fields.

W1C, reset, stall, credit, and ATS controls have side effects that are not represented in this header. Correct sequencing, polling, and synchronization must be enforced by the calling driver code.

## Test/Build Signals

A basic build signal is successful preprocessing and compilation of AMDGPU sources that include this header. Since there are no functions, direct unit tests are unlikely; validation comes from macro availability, absence of duplicate definitions, and correct pairing with register-address headers.

Useful static checks include verifying that every used `<REGISTER>__<FIELD>__SHIFT` has a matching `<REGISTER>__<FIELD>_MASK`, that masks fit inside 32 bits, and that repeated register-family counts match driver loop bounds.

Runtime validation would come from hardware or emulator paths that exercise ATHUB setup: peer BAR programming, virtual reset behavior, ATS enablement, credit configuration, sticky-status clear paths, and RPB performance counter reads. Build failures usually indicate missing or renamed macros; runtime failures are more likely to surface as GPU initialization, peer access, reset, or performance counter issues.
