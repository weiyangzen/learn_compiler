# Research: sources/linux/drivers/gpu/drm/amd/include/soc15_ih_clientid.h

## Purpose

This header defines interrupt-handler client IDs for AMDGPU SOC15/Vega10+ and SOC21 hardware families. These IDs identify the hardware client that generated an interrupt, allowing the interrupt handler to route events to the correct block-specific logic and to print meaningful client names.

## Important APIs/Data Structures

- `enum soc15_ih_clientid` maps Vega10+ interrupt clients from `SOC15_IH_CLIENTID_IH = 0x00` through `SOC15_IH_CLIENTID_MP1 = 0x1f`, followed by `SOC15_IH_CLIENTID_MAX`.
- SOC15 aliases map newer or extra engine names to existing client values, including `SOC15_IH_CLIENTID_VCN`, `SOC15_IH_CLIENTID_VCN1`, `SOC15_IH_CLIENTID_SDMA2` through `SOC15_IH_CLIENTID_SDMA7`, `SOC15_IH_CLIENTID_SDMA3_Sienna_Cichlid`, and `SOC15_IH_CLIENTID_VMC1`.
- `extern const char *soc15_ih_clientid_name[];` declares the name table that must correspond to the SOC15 enum values.
- `enum soc21_ih_clientid` defines a separate SOC21 client namespace with entries such as `SOC21_IH_CLIENTID_DCN`, `SOC21_IH_CLIENTID_GFX`, `SOC21_IH_CLIENTID_IMU`, `SOC21_IH_CLIENTID_VCN`, `SOC21_IH_CLIENTID_VPE`, `SOC21_IH_CLIENTID_LSDMA`, `SOC21_IH_CLIENTID_MP0`, and `SOC21_IH_CLIENTID_MP1`.

## Control Flow

There is no executable control flow in this header. The runtime flow appears in consumers: the interrupt ring supplies a client ID, driver code compares it with the appropriate enum for the ASIC family, then dispatches or logs the interrupt source.

The SOC15 comment explicitly states that updates to `enum soc15_ih_clientid` require updating `soc15_ih_clientid_name` as well. This creates a data/control contract between numeric enum order and the external string table.

## Dependencies

The header has no includes and only depends on C enum support. It depends semantically on the definition of `soc15_ih_clientid_name[]` in another AMDGPU source file and on interrupt packet formats that encode these client IDs.

The SOC15 and SOC21 enums are independent namespaces. Code must choose the enum that matches the ASIC generation instead of mixing similarly named constants across families.

## Integration Points

- AMDGPU interrupt handling uses these IDs to route IH events to graphics, SDMA, display, memory, power, multimedia, and fabric handlers.
- Diagnostic and tracing paths can use `soc15_ih_clientid_name[]` to turn SOC15 client IDs into readable names.
- Multimedia integration uses aliases such as `SOC15_IH_CLIENTID_VCN = SOC15_IH_CLIENTID_UVD` and `SOC15_IH_CLIENTID_VCN1 = SOC15_IH_CLIENTID_UVD1` to bridge legacy UVD names and newer VCN names.
- Sienna Cichlid-specific SDMA routing is captured by `SOC15_IH_CLIENTID_SDMA3_Sienna_Cichlid`, which aliases the `ISP` client value rather than the generic `SOC15_IH_CLIENTID_SDMA3` alias.

## Risks

- The SOC15 name table can drift from the enum. The in-file warning says enum updates should also update `soc15_ih_clientid_name`; failing to do so can produce wrong diagnostics or out-of-bounds indexing.
- Several aliases intentionally reuse numeric IDs. Dispatch code that treats enum names as unique wire values may double-handle or misclassify interrupts.
- SOC15 and SOC21 share some names but not a complete identical map. Cross-generation code needs explicit family selection before interpreting client IDs.
- `SOC15_IH_CLIENTID_MAX` appears before aliases. Loops or array bounds should use it for the canonical 0x00-0x1f SOC15 range and should not expect alias entries to increase the count.

## Test/Build Signals

- AMDGPU build coverage validates that enum names and the external `soc15_ih_clientid_name[]` declaration still match consuming code.
- Interrupt-path testing should verify representative clients for graphics, SDMA, display, VCN/UVD, and power management on SOC15 hardware.
- Diagnostics should be checked for correct client-name rendering, especially after adding or changing canonical SOC15 enum entries.
- Cross-generation tests should confirm that SOC21 interrupt packets are decoded with `enum soc21_ih_clientid`, not the SOC15 name table.
