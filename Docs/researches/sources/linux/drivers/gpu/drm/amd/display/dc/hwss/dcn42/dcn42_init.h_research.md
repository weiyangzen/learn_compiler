# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn42/dcn42_init.h

## Purpose
This header declares the DCN 4.2 hardware sequencer table initialization function. It is the small public contract used by DCN42 resource/ASIC setup code to install DCN42 HWSS callbacks.

## Important APIs/Data Structures
The only API is `void dcn42_hw_sequencer_init_functions(struct dc *dc);`. The header forward-declares `struct dc` and uses the include guard `__DC_DCN42_INIT_H__`.

## Control Flow
There is no executable logic. Including this header allows a caller to invoke the initializer implemented in `dcn42_init.c`, which assigns `dc->hwss` and `dc->hwseq->funcs`.

## Dependencies
The header has no includes and only requires the `struct dc` forward declaration for the function prototype. This keeps resource initialization code from depending on the full DCN42 HWSS implementation headers unless needed.

## Integration Points
The declaration integrates with the DCN42 resource construction path and with `dcn42_init.c` itself. It is the entry point for selecting the DCN42 sequencer table before display operations begin.

## Risks
The end comment names the DCN401 guard even though the active guard is `__DC_DCN42_INIT_H__`; this is cosmetic but can confuse readers reviewing guard consistency. Functional risk is limited to prototype drift or missing linkage if the implementation is not built.

## Test/Build Signals
Successful compilation of any DCN42 setup code including this header verifies the declaration. Link-time success confirms `dcn42_hw_sequencer_init_functions` is present. Runtime confirmation comes from DCN42 systems dispatching through the installed hardware sequencer tables.
