# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn201/dcn201_opp.c

## Purpose
This file constructs DCN201 output pixel processor instances and binds them to a function table mostly inherited from OPP1/OPP2 helpers.

## Important APIs/Data Structures
The main public API is `dcn201_opp_construct()`. The function table `dcn201_opp_funcs` includes dynamic expansion, format, bit-depth reduction, stereo, clock control, display pattern generator, DPG dimensions/blanking, blank color, destroy, and left-edge extra-pixel callbacks. The wrapper is `struct dcn201_opp`.

## Control Flow
Construction stores context, instance, vtable, and register/mask/shift tables. Runtime operations are dispatched through inherited callbacks; this file itself does not program registers outside construction.

## Dependencies
The file depends on `dm_services.h`, `dcn201_opp.h`, `reg_helper.h`, and inherited OPP helper functions from DCN10/DCN20 layers.

## Integration Points
Resource construction creates OPP instances through this constructor. Display pipe code calls the generic `output_pixel_processor` vtable to program formatting and DPG behavior.

## Risks
The function table assumes inherited helper functions are compatible with the DCN201 register layout. `is_write_to_ram_a_safe` exists in the wrapper but is not initialized here, so users must not rely on a constructor-set value unless handled elsewhere.

## Test/Build Signals
Build requires all referenced OPP helper symbols and fields. Runtime signals include correct format setup, bit-depth reduction, stereo programming, pattern generator behavior, blanking state, and left-edge extra-pixel programming.
