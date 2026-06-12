# Research: sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn31.h

## Purpose
Defines the DCN 3.1 DMUB register surface and hardware operation prototypes used by the DMUB service for DCN31-class ASICs. It is a generation-specific contract: it names the DMCUB registers, fields, register table structs, and service entry points that `dmub_srv.c` installs for DCN31, DCN31B, and related variants.

## Important APIs/Data Structures
The central macros are `DMUB_DCN31_REGS()` and `DMUB_DCN31_FIELDS()`, which expand through `DMUB_SR` and `DMUB_SF` to generate offsets, masks, and shifts. `struct dmub_srv_dcn31_reg_offset`, `struct dmub_srv_dcn31_reg_mask`, `struct dmub_srv_dcn31_reg_shift`, and `struct dmub_srv_dcn31_regs` hold that generated register metadata. Public functions cover reset, backdoor firmware load, window setup, inbox/outbox register access, GPINT, boot options, diagnostics, PSR-SU capability, and detect-needed status.

## Control Flow
This header has no runtime control flow. It shapes compile-time expansion and dispatch: C files instantiate a `dmub_srv_dcn31_regs` table, and `dmub_srv_hw_setup()` wires these prototypes into `dmub->hw_funcs`.

## Dependencies
It includes `dmub_dcn20.h` for inherited DMCUB internal register macros and DMUB types. Function signatures depend on `struct dmub_srv`, `struct dmub_window`, `struct dmub_region`, GPINT unions, firmware boot unions, and hardware parameter structs from the DMUB service headers.

## Integration Points
The register table is consumed by `dmub_reg.h` macros through `dmub->regs_dcn31`. DCN314, DCN315, and DCN316 reuse the same offset struct shape with variant-specific register tables. `dmub_srv.c` uses this header to populate generation-specific hardware callbacks.

## Risks
Register macro order must match the generated struct layout used by initializer files. Field names are tied to generated DCN register headers, so mismatches fail at compile time or corrupt register programming. The header declares broad hardware operations but does not enforce that every variant supplies compatible fields.

## Test/Build Signals
Build failures would show as missing generated register symbols, bad struct initializers, or unresolved `dmub_dcn31_*` symbols. Runtime validation depends on DMUB boot, mailbox traffic, GPINT response, PSR-SU checks, and diagnostic register capture on DCN31 hardware.
