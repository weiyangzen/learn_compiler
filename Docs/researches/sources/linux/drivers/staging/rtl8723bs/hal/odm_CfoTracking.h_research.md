# Research: sources/linux/drivers/staging/rtl8723bs/hal/odm_CfoTracking.h

## Purpose
Declares CFO tracking thresholds, state, and public functions for the ODM CFO mechanism.

## Important APIs/Data Structures
Defines `CFO_TH_XTAL_HIGH`, `CFO_TH_XTAL_LOW`, and `CFO_TH_ATC`; declares `struct cfo_tracking` with ATC status, crystal cap values, CFO tails, previous average, packet counters, and control flags. Prototypes include `ODM_CfoTrackingReset`, `ODM_CfoTrackingInit`, `ODM_CfoTracking`, and `odm_parsing_cfo`.

## Control Flow
No executable flow exists in the header. The structure fields define the state transitions used by `odm_CfoTracking.c`: reset/init baseline, packet parsing updates, average-difference filtering, crystal-cap adjustment, and ATC toggling.

## Dependencies
Requires basic driver integer and bool types through the ODM include chain.

## Integration Points
Included by `odm.h` and `odm_precomp.h`; the state is embedded in `struct dm_odm_t`.

## Risks
The prototype for `ODM_CfoTrackingReset` is split across lines but syntactically valid. The state stores only two CFO tails, matching path A/B assumptions.

## Test/Build Signals
Compile success is the primary signal. Runtime validation belongs to the `.c` file and should check threshold behavior and packet counter updates.
