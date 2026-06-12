# Research: sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn315.h

## Purpose
Defines the DCN315-specific field list for a DCN31-shaped DMUB register table and declares the exported table object. It exists because DCN315 shares most DCN31 registers but has different interrupt field names.

## Important APIs/Data Structures
The main macro is `DMUB_DCN315_FIELDS()`, expanding fields for DMCUB control, secure reset, code windows, VM framebuffer base/offset, inbox0 write pointer, and GPINT2 interrupt enable/ack. It declares `extern const struct dmub_srv_dcn31_regs dmub_srv_dcn315_regs`.

## Control Flow
No runtime control flow. The macro is expanded by `dmub_dcn315.c` to populate mask and shift structs in the same layout expected by common DCN31 code.

## Dependencies
Includes `dmub_dcn31.h` for the shared register-list shape, register structs, and service type declarations.

## Integration Points
Used by `dmub_dcn315.c` and selected from `dmub_srv.c` for `DMUB_ASIC_DCN315`. It keeps the DCN315 path on common DCN31 callbacks while swapping register metadata.

## Risks
The field list must stay compatible with the fields accessed by shared DCN31 functions. The GPINT2 naming difference is especially sensitive because the common code may conceptually operate on GPINT acknowledgements while the table maps them to DCN315-specific hardware names.

## Test/Build Signals
Build catches missing generated field macros. Runtime test signals include correct mailbox setup, GPINT dataout clearing, interrupt enable/ack toggling, and no register programming faults on DCN315 hardware.
