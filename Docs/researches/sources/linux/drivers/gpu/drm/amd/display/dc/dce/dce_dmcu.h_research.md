# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_dmcu.h

## Purpose
Declares DCE/DCN DMCU register metadata, object layout, PSR mailbox payload bitfields, and DMCU constructors/destructor.

## Important APIs/data structures
- Register macros define DCE60, DCE80, DCE110, DCN10, and DCN20 register sets.
- `struct dce_dmcu_registers`, `struct dce_dmcu_shift`, and `struct dce_dmcu_mask` hold register addresses and field descriptors.
- `struct dce_dmcu` embeds the generic `struct dmcu`.
- `union dce_dmcu_psr_config_data_reg1`, `reg2`, `reg3`, and `wait_loop_reg1` define exact mailbox packing for PSR setup and wait-loop commands.
- Constructors are `dce_dmcu_create()`, `dcn10_dmcu_create()`, `dcn20_dmcu_create()`, `dcn21_dmcu_create()`, plus `dce_dmcu_destroy()`.

## Control flow
The header has no runtime flow. It defines the ABI between driver code and DMCU firmware mailbox registers; implementation code fills the union fields and writes them to `MASTER_COMM_DATA_REG*`.

## Dependencies
Includes `dmcu.h` for the base object and generic DMCU function table. Register macros depend on generated register names and on config guards such as `CONFIG_DRM_AMD_DC_SI`.

## Integration points
ASIC resource files expand the register/mask lists and pass them to the generation-specific constructor. PSR code and other display features consume the created `struct dmcu` through generic callbacks, while the packed unions keep mailbox layout centralized.

## Risks
The PSR mailbox bitfield layout is firmware ABI; changing field widths or order breaks DMCU communication. The final include guard comment says `_DCE_ABM_H_`, which is cosmetic but misleading. Some fields in `DMCU_REG_FIELD_LIST` refer to link/secondary-packet concepts that are not actively used in this implementation but still need valid mask metadata where referenced elsewhere.

## Test/build signals
Compile-time signals are successful expansion of DMCU register/mask lists across ASIC generations. Runtime validation is indirect through DMCU init, PSR setup, mailbox acknowledgement, and generation-specific constructor selection.
