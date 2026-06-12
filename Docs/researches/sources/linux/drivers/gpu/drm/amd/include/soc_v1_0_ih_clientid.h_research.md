# Research: sources/linux/drivers/gpu/drm/amd/include/soc_v1_0_ih_clientid.h

## Purpose

`soc_v1_0_ih_clientid.h` defines interrupt-handler client IDs for AMD SoC v1.0 devices. It gives driver interrupt decode paths stable symbolic names for the source client encoded in interrupt vectors, and declares a companion name table used for diagnostics or tracing.

## Important APIs/data structures

- Include guard: `__SOC_V1_0_IH_CLIENTID_H__`.
- External table declaration: `extern const char *soc_v1_0_ih_clientid_name[];`
  - Consumers can map client ID values to human-readable names when the backing definition is linked.
- `enum soc_v1_0_ih_clientid`: numeric client ID encodings:
  - Core/fabric clients: `IH`, `ATHUB`, `BIF`, `DF`, `ROM_SMUIO`.
  - Graphics clients: `RLC`, `GFX`, `GRBM_CP`, `GC_AID`, `GC_UTCL2`.
  - Media clients: `VCN1`, `VCN`.
  - Management/power clients: `IMU`, `THM`, `PWR`, `MP0`, `MP1`.
  - Memory/DMA clients: `VMC`, `LSDMA`.
  - Other encoded source: `SOC_V1_0_IH_CLIENTID_nHT = 0x1c`.
  - Sentinel: `SOC_V1_0_IH_CLIENTID_MAX`.

The enum values are sparse and match hardware interrupt source encodings. `SOC_V1_0_IH_CLIENTID_MAX` is a sentinel, not a valid source ID.

## Control flow

The header has no executable control flow. Runtime control flow occurs in downstream interrupt code: an interrupt vector supplies a client ID, the driver compares it against this enum, dispatches to component-specific handling, or indexes `soc_v1_0_ih_clientid_name[]` for logs.

## Dependencies

This header has no local includes. It depends on an out-of-line definition of `soc_v1_0_ih_clientid_name[]` somewhere else in the AMDGPU driver. Consumers must also use bounds checks because the enum is sparse and hardware-originated values may not be valid array indexes.

## Integration points

- Interrupt handler decode for AMD SoC v1.0 hardware.
- Logging/debug paths that print decoded interrupt client names.
- Component-specific interrupt dispatch for graphics, media, power, memory, DMA, and fabric blocks.
- Hardware documentation and firmware event formats, because the numeric IDs are externally defined by the interrupt ring/vector encoding.

## Risks

- Sparse values mean code that assumes dense enum ordinals can mis-index the name table or skip valid clients.
- The table declaration lacks a visible size here; consumers should use `SOC_V1_0_IH_CLIENTID_MAX` carefully and still validate actual IDs before indexing.
- `SOC_V1_0_IH_CLIENTID_nHT` uses `0X1c` with an uppercase `X`; this is valid C but visually inconsistent.
- Renaming or renumbering any ID can break interrupt dispatch or diagnostics for affected hardware blocks.

## Test/build signals

- Build signal: consumers link successfully only when `soc_v1_0_ih_clientid_name[]` has a matching external definition.
- Runtime signal: interrupt logs should show expected client names for SoC v1.0 vectors and route events to the correct subsystem handlers.
- Negative signal: unknown-client messages, out-of-bounds table access, or misrouted interrupts after enum edits would indicate contract drift.
- No local unit tests exist in this header; validation is integration-level through AMDGPU interrupt handling.
