# Research: sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn314.h

## Purpose
Declares the DCN314 DMUB register table and PSR-SU capability helper. It is the narrow public interface between the DCN314 register-table implementation and the common DMUB service dispatch.

## Important APIs/Data Structures
Exports `extern const struct dmub_srv_dcn31_regs dmub_srv_dcn314_regs` and declares `bool dmub_dcn314_is_psrsu_supported(struct dmub_srv *dmub)`. Both reuse DCN31 register data structures from `dmub_dcn31.h`.

## Control Flow
No executable control flow exists in the header. It enables `dmub_srv.c` to select DCN314-specific data and capability logic when the ASIC enum is `DMUB_ASIC_DCN314`.

## Dependencies
Includes `dmub_dcn31.h`, which supplies `struct dmub_srv_dcn31_regs`, `struct dmub_srv`, and the shared DCN31 hardware-operation declarations.

## Integration Points
Included by `dmub_dcn314.c` and `dmub_srv.c`. It integrates DCN314 into the DCN31 path without duplicating reset, mailbox, or boot functions.

## Risks
Because it only declares a table and one predicate, correctness depends on the implementation matching the DCN31 register struct layout and on service setup assigning it for the right ASIC.

## Test/Build Signals
Build failures would appear as unresolved `dmub_srv_dcn314_regs` or `dmub_dcn314_is_psrsu_supported` references. Runtime signal is correct DCN314 selection in `dmub_srv_hw_setup()` and correct PSR-SU behavior by firmware version.
