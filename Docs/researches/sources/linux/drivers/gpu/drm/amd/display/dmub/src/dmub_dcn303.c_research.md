# Research: sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn303.c

## Purpose
`dmub_dcn303.c` materializes the common DMUB register table for DCN 3.0.3 hardware. It is a lightweight ASIC adaptation layer that selects the correct DCN 3.0.3 offset and mask headers.

## Important APIs/Data Structures
The exported object is `dmub_srv_dcn303_regs`, a `struct dmub_srv_common_regs`. It contains offsets, masks, and shifts for the common DMUB register contract inherited from DCN20.

## Control Flow
The file has no executable runtime flow. It uses compile-time macro expansion to populate `dmub_srv_dcn303_regs`: common register names become offsets, and common field names become masks and shifts.

## Dependencies
It includes `../dmub_srv.h`, `dmub_reg.h`, `dmub_dcn303.h`, `sienna_cichlid_ip_offset.h`, `dcn/dcn_3_0_3_offset.h`, and `dcn/dcn_3_0_3_sh_mask.h`. The file uses an SPDX MIT marker and the `DCN_BASE__INST0_SEG##seg` base macro.

## Integration Points
The DMUB service can select this register table for DCN303 hardware while reusing common hardware functions. The Makefile includes `dmub_dcn303.o`, making the table available to the display build.

## Risks
The table assumes DCN303 remains compatible with the common register list. Pairing the DCN 3.0.3 register headers with the wrong IP offset header would misplace register accesses.

## Test/Build Signals
Build success confirms all common register/field names resolve against DCN 3.0.3 headers. Runtime signals are indirect through successful DMUB initialization, command exchange, and diagnostics on DCN303 hardware.
