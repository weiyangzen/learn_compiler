# Research: sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn20.h

## Purpose
`dmub_dcn20.h` defines the common DCN20-era DMUB register map abstraction and declares the baseline hardware function interface used by DCN20 and several later derivative backends.

## Important APIs/Data Structures
The key macros are `DMUB_COMMON_REGS`, `DMCUB_INTERNAL_REGS`, and `DMUB_COMMON_FIELDS`. These macro lists drive generation of `struct dmub_srv_common_reg_offset`, `struct dmub_srv_common_reg_mask`, `struct dmub_srv_common_reg_shift`, and `struct dmub_srv_common_regs`.

The header declares `dmub_srv_dcn20_regs` and the DCN20 hardware functions for reset, firmware loading, region setup, mailbox setup and pointer access, support checks, GPINT access, boot status/options, cached inbox/trace-buffer support, time reads, and diagnostics.

## Control Flow
The header is declarative. Its macro lists are expanded by implementation files after defining `DMUB_SR` or `DMUB_SF`, allowing each ASIC-specific `.c` file to instantiate offsets, masks, and shifts from the relevant register headers while preserving a common structure layout.

## Dependencies
It includes `../inc/dmub_cmd.h` for DMUB ABI types such as `union dmub_gpint_data_register`, `union dmub_fw_boot_status`, and `union dmub_fw_boot_options`. It forward declares `struct dmub_srv`; other parameter types are supplied transitively by the command/service headers included by implementation users.

## Integration Points
Later files in this work item include this header directly or indirectly. DCN21, DCN30, DCN301, DCN302, and DCN303 reuse `struct dmub_srv_common_regs` and the common register/field macros, making this header the compatibility contract for those register tables and shared function implementations.

## Risks
Changing the macro lists changes the shape of generated register tables across multiple ASIC generations. Adding fields requires all instantiating ASIC register headers to provide offsets, masks, and shifts. Function declarations must match the hardware dispatch table expectations in the DMUB service code.

## Test/Build Signals
The strongest build signal is that every DCN implementation expanding `DMUB_COMMON_REGS` and `DMUB_COMMON_FIELDS` compiles against its selected register headers. Link signals confirm declared functions are implemented in `dmub_dcn20.c` or intentionally reused by derivative backends.
